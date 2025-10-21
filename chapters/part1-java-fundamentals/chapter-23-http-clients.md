# Chapter 23: HTTP Clients - Talking to the World

> "The web is more a social creation than a technical one. I designed it for a social effect—to help people work together—and not as a technical toy." - Tim Berners-Lee

Welcome to Chapter 23, where we'll learn how to make your Java application talk to the rest of the world via HTTP. Whether you're consuming REST APIs, downloading files, or integrating with third-party services, you'll need to make HTTP requests.

The good news? As of Java 11, we have a modern, built-in HTTP client that actually doesn't make you want to cry. Say goodbye to the ancient `HttpURLConnection` and hello to the sleek `java.net.http.HttpClient`.

In this chapter, we'll explore:
- The evolution of HTTP clients in Java
- The modern HttpClient API (Java 11+)
- Making synchronous and asynchronous requests
- Handling different HTTP methods (GET, POST, PUT, DELETE)
- Authentication (Basic, Bearer tokens)
- Request and response handling
- Error handling and retries
- Building a production-ready REST client

## 23.1 The Dark Ages: HttpURLConnection

Before Java 11, we had `HttpURLConnection`. Let's look at it briefly, just so you appreciate what we have now.

### The Old Way (Don't Do This)

```java
// This is what HTTP requests looked like before Java 11
// (Included here for historical context only)
URL url = new URL("https://api.example.com/users");
HttpURLConnection connection = (HttpURLConnection) url.openConnection();

try {
    connection.setRequestMethod("GET");
    connection.setRequestProperty("Accept", "application/json");

    int responseCode = connection.getResponseCode();

    if (responseCode == 200) {
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(connection.getInputStream()))) {

            StringBuilder response = new StringBuilder();
            String line;
            while ((line = reader.readLine()) != null) {
                response.append(line);
            }

            String json = response.toString();
            // Finally, you have the response!
        }
    }
} finally {
    connection.disconnect();
}
```

This is:
- Verbose (look at all that boilerplate!)
- Error-prone (so many things to close!)
- Clunky (why is everything so manual?)
- Only synchronous (no built-in async support)

Now let's see the modern way.

## 23.2 The Modern Way: java.net.http.HttpClient

Java 11 introduced a brand new HTTP client API that's:
- Fluent and readable
- Supports HTTP/2 and HTTP/1.1
- Asynchronous by default
- Reactive Streams compatible
- Actually pleasant to use!

### Creating an HttpClient

```java
import java.net.http.HttpClient;

// Simple client
HttpClient client = HttpClient.newHttpClient();

// Customized client
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)  // Prefer HTTP/2
    .followRedirects(HttpClient.Redirect.NORMAL)  // Follow redirects
    .connectTimeout(Duration.ofSeconds(10))  // Connection timeout
    .build();
```

**Pro tip**: Create one `HttpClient` instance and reuse it throughout your application. It's thread-safe and expensive to create.

### Making a Simple GET Request

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class SimpleGetExample {
    public static void main(String[] args) throws Exception {
        // Create client
        HttpClient client = HttpClient.newHttpClient();

        // Build request
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://api.github.com/users/torvalds"))
            .header("Accept", "application/json")
            .GET()  // GET is the default, but explicit is nice
            .build();

        // Send request and get response
        HttpResponse<String> response = client.send(
            request,
            HttpResponse.BodyHandlers.ofString()
        );

        // Check status and print body
        System.out.println("Status: " + response.statusCode());
        System.out.println("Body: " + response.body());
    }
}
```

Much cleaner! Let's break it down:

1. **HttpClient**: The client that sends requests
2. **HttpRequest**: The request you want to send
3. **HttpResponse**: The response you get back
4. **BodyHandler**: Tells the client how to process the response body

## 23.3 HTTP Methods

The HttpClient supports all standard HTTP methods.

### GET - Retrieve Data

```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users/123"))
    .GET()
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

### POST - Create Data

```java
String json = "{\"name\":\"Alice\",\"email\":\"alice@example.com\"}";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString(json))
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

System.out.println("Status: " + response.statusCode());  // 201 Created
System.out.println("Response: " + response.body());
```

### PUT - Update Data

```java
String json = "{\"name\":\"Alice Updated\",\"email\":\"alice.new@example.com\"}";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users/123"))
    .header("Content-Type", "application/json")
    .PUT(HttpRequest.BodyPublishers.ofString(json))
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

### DELETE - Remove Data

```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users/123"))
    .DELETE()
    .build();

HttpResponse<Void> response = client.send(request, HttpResponse.BodyHandlers.discarding());

System.out.println("Status: " + response.statusCode());  // 204 No Content
```

### PATCH - Partial Update

```java
String json = "{\"email\":\"newemail@example.com\"}";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users/123"))
    .header("Content-Type", "application/json")
    .method("PATCH", HttpRequest.BodyPublishers.ofString(json))
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

## 23.4 Request Bodies

The `BodyPublishers` class provides various ways to send data.

### String Body

```java
String json = "{\"name\":\"Alice\"}";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString(json))
    .build();
```

### Byte Array Body

```java
byte[] data = "Hello, World!".getBytes(StandardCharsets.UTF_8);

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/upload"))
    .POST(HttpRequest.BodyPublishers.ofByteArray(data))
    .build();
```

### File Body

```java
Path file = Paths.get("document.pdf");

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/upload"))
    .header("Content-Type", "application/pdf")
    .POST(HttpRequest.BodyPublishers.ofFile(file))
    .build();
```

### Form Data

```java
String formData = "username=alice&password=secret123";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/login"))
    .header("Content-Type", "application/x-www-form-urlencoded")
    .POST(HttpRequest.BodyPublishers.ofString(formData))
    .build();
```

### Multipart Form Data (File Upload)

For multipart/form-data, you need to build it manually or use a library:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class MultipartBuilder {
    private final String boundary;
    private final StringBuilder content;

    public MultipartBuilder() {
        this.boundary = "----Boundary" + System.currentTimeMillis();
        this.content = new StringBuilder();
    }

    public MultipartBuilder addField(String name, String value) {
        content.append("--").append(boundary).append("\r\n");
        content.append("Content-Disposition: form-data; name=\"").append(name).append("\"\r\n\r\n");
        content.append(value).append("\r\n");
        return this;
    }

    public MultipartBuilder addFile(String name, Path file) throws IOException {
        String filename = file.getFileName().toString();
        String mimeType = Files.probeContentType(file);

        content.append("--").append(boundary).append("\r\n");
        content.append("Content-Disposition: form-data; name=\"").append(name)
               .append("\"; filename=\"").append(filename).append("\"\r\n");
        content.append("Content-Type: ").append(mimeType).append("\r\n\r\n");

        // In reality, you'd need to read the file as bytes
        // This is simplified for demonstration
        content.append(Files.readString(file)).append("\r\n");
        return this;
    }

    public String build() {
        content.append("--").append(boundary).append("--\r\n");
        return content.toString();
    }

    public String getContentType() {
        return "multipart/form-data; boundary=" + boundary;
    }
}

// Usage:
MultipartBuilder builder = new MultipartBuilder();
builder.addField("title", "My Document")
       .addFile("file", Paths.get("document.pdf"));

String body = builder.build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/upload"))
    .header("Content-Type", builder.getContentType())
    .POST(HttpRequest.BodyPublishers.ofString(body))
    .build();
```

## 23.5 Response Handling

The `BodyHandlers` class provides different ways to handle responses.

### String Response

```java
HttpResponse<String> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofString()
);

String body = response.body();
```

### Byte Array Response

```java
HttpResponse<byte[]> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofByteArray()
);

byte[] bytes = response.body();
```

### File Response (Download)

```java
Path destination = Paths.get("downloaded-file.pdf");

HttpResponse<Path> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofFile(destination)
);

System.out.println("Downloaded to: " + response.body());
```

### Stream Response (Large Files)

For large files, stream the response instead of loading it all into memory:

```java
HttpResponse<InputStream> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofInputStream()
);

try (InputStream in = response.body();
     FileOutputStream out = new FileOutputStream("large-file.zip")) {

    byte[] buffer = new byte[8192];
    int bytesRead;
    while ((bytesRead = in.read(buffer)) != -1) {
        out.write(buffer, 0, bytesRead);
    }
}
```

### Discard Response (No Body Needed)

```java
// For DELETE requests or when you only care about status code
HttpResponse<Void> response = client.send(
    request,
    HttpResponse.BodyHandlers.discarding()
);

System.out.println("Status: " + response.statusCode());
```

### Custom Response Processing

```java
// Process response as it arrives
HttpResponse<String> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8)
);

// Access headers
HttpHeaders headers = response.headers();
headers.firstValue("Content-Type").ifPresent(System.out::println);
headers.map().forEach((key, values) -> {
    System.out.println(key + ": " + String.join(", ", values));
});

// Access status
int status = response.statusCode();
System.out.println("Status: " + status);

// Access body
String body = response.body();
```

## 23.6 Asynchronous Requests

One of the best features of the modern HttpClient is built-in async support.

### Async GET Request

```java
import java.util.concurrent.CompletableFuture;

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.github.com/users/torvalds"))
    .build();

// Send async - returns CompletableFuture
CompletableFuture<HttpResponse<String>> futureResponse = client.sendAsync(
    request,
    HttpResponse.BodyHandlers.ofString()
);

// Process when complete
futureResponse
    .thenApply(HttpResponse::body)
    .thenAccept(body -> System.out.println("Response: " + body))
    .exceptionally(e -> {
        System.err.println("Error: " + e.getMessage());
        return null;
    });

// Don't block the main thread
System.out.println("Request sent, doing other work...");

// If you need to wait (for demo purposes)
futureResponse.join();
```

### Multiple Concurrent Requests

```java
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.stream.Collectors;

public class ConcurrentRequests {
    public static void main(String[] args) {
        HttpClient client = HttpClient.newHttpClient();

        List<String> users = List.of("torvalds", "octocat", "defunkt");

        // Create requests for all users
        List<CompletableFuture<String>> futures = users.stream()
            .map(username -> {
                HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create("https://api.github.com/users/" + username))
                    .build();

                return client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
                    .thenApply(HttpResponse::body);
            })
            .collect(Collectors.toList());

        // Wait for all to complete
        CompletableFuture<Void> allDone = CompletableFuture.allOf(
            futures.toArray(new CompletableFuture[0])
        );

        // Process results
        allDone.thenRun(() -> {
            futures.forEach(future -> {
                try {
                    String response = future.get();
                    System.out.println("Got response: " + response.substring(0, 100) + "...");
                } catch (Exception e) {
                    System.err.println("Error: " + e.getMessage());
                }
            });
        }).join();
    }
}
```

## 23.7 Authentication

Most real-world APIs require authentication.

### Basic Authentication

```java
import java.util.Base64;

String username = "user";
String password = "pass";
String credentials = username + ":" + password;
String encoded = Base64.getEncoder().encodeToString(credentials.getBytes(StandardCharsets.UTF_8));

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/protected"))
    .header("Authorization", "Basic " + encoded)
    .build();
```

Or use the built-in authenticator:

```java
HttpClient client = HttpClient.newBuilder()
    .authenticator(new Authenticator() {
        @Override
        protected PasswordAuthentication getPasswordAuthentication() {
            return new PasswordAuthentication("user", "pass".toCharArray());
        }
    })
    .build();

// Now the client automatically handles Basic auth
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/protected"))
    .build();
```

### Bearer Token (JWT)

```java
String token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...";

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/protected"))
    .header("Authorization", "Bearer " + token)
    .build();
```

### API Key

```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/data"))
    .header("X-API-Key", "your-api-key-here")
    .build();
```

## 23.8 Error Handling

Proper error handling is crucial for production code.

### HTTP Status Codes

```java
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

int status = response.statusCode();

if (status >= 200 && status < 300) {
    // Success
    System.out.println("Success: " + response.body());
} else if (status == 400) {
    // Bad Request
    throw new IllegalArgumentException("Bad request: " + response.body());
} else if (status == 401) {
    // Unauthorized
    throw new SecurityException("Authentication required");
} else if (status == 404) {
    // Not Found
    throw new IllegalArgumentException("Resource not found");
} else if (status == 429) {
    // Too Many Requests (rate limited)
    String retryAfter = response.headers().firstValue("Retry-After").orElse("60");
    throw new RuntimeException("Rate limited. Retry after " + retryAfter + " seconds");
} else if (status >= 500) {
    // Server Error
    throw new RuntimeException("Server error: " + status);
} else {
    throw new RuntimeException("Unexpected status: " + status);
}
```

### Network Errors

```java
try {
    HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
    // Process response...

} catch (IOException e) {
    // Network error (connection timeout, DNS failure, etc.)
    System.err.println("Network error: " + e.getMessage());
    throw new RuntimeException("Failed to connect to API", e);

} catch (InterruptedException e) {
    // Request was interrupted
    Thread.currentThread().interrupt();
    throw new RuntimeException("Request interrupted", e);
}
```

### Retries with Exponential Backoff

```java
public class RetryableClient {
    private final HttpClient client;
    private final int maxRetries;

    public RetryableClient(int maxRetries) {
        this.client = HttpClient.newHttpClient();
        this.maxRetries = maxRetries;
    }

    public HttpResponse<String> sendWithRetry(HttpRequest request) throws IOException, InterruptedException {
        int attempt = 0;
        long delay = 1000; // Start with 1 second

        while (true) {
            try {
                HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

                // Retry on 5xx errors
                if (response.statusCode() >= 500 && response.statusCode() < 600) {
                    throw new IOException("Server error: " + response.statusCode());
                }

                // Success or 4xx (client error - don't retry)
                return response;

            } catch (IOException e) {
                attempt++;
                if (attempt >= maxRetries) {
                    throw new IOException("Failed after " + maxRetries + " retries", e);
                }

                System.err.println("Attempt " + attempt + " failed, retrying in " + delay + "ms...");
                Thread.sleep(delay);

                // Exponential backoff: 1s, 2s, 4s, 8s, ...
                delay *= 2;
            }
        }
    }
}

// Usage:
RetryableClient client = new RetryableClient(3);
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/unstable"))
    .build();

HttpResponse<String> response = client.sendWithRetry(request);
```

## 23.9 Timeouts

Always set timeouts to prevent hanging forever.

### Connection Timeout

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(10))  // Connection timeout
    .build();
```

### Request Timeout

```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/slow"))
    .timeout(Duration.ofSeconds(30))  // Request timeout
    .build();

try {
    HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
} catch (HttpTimeoutException e) {
    System.err.println("Request timed out after 30 seconds");
}
```

## 23.10 Mini-Project: REST API Client

Let's build a production-ready REST client for a hypothetical user management API.

### Project Structure

```
rest-client/
├── src/main/java/com/example/client/
│   ├── model/
│   │   ├── User.java
│   │   └── ApiError.java
│   ├── exception/
│   │   ├── ApiException.java
│   │   └── RateLimitException.java
│   ├── UserApiClient.java
│   └── Main.java
└── pom.xml
```

### 1. Model Classes

```java
// User.java
package com.example.client.model;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

@JsonIgnoreProperties(ignoreUnknown = true)
public class User {
    private String id;
    private String name;
    private String email;

    @JsonProperty("created_at")
    private String createdAt;

    // Constructors
    public User() {}

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    // Getters and setters
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getCreatedAt() { return createdAt; }
    public void setCreatedAt(String createdAt) { this.createdAt = createdAt; }

    @Override
    public String toString() {
        return String.format("User{id='%s', name='%s', email='%s'}", id, name, email);
    }
}

// ApiError.java
package com.example.client.model;

public class ApiError {
    private String message;
    private int code;

    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }

    public int getCode() { return code; }
    public void setCode(int code) { this.code = code; }

    @Override
    public String toString() {
        return String.format("ApiError{code=%d, message='%s'}", code, message);
    }
}
```

### 2. Custom Exceptions

```java
// ApiException.java
package com.example.client.exception;

public class ApiException extends Exception {
    private final int statusCode;
    private final String responseBody;

    public ApiException(String message, int statusCode, String responseBody) {
        super(message);
        this.statusCode = statusCode;
        this.responseBody = responseBody;
    }

    public int getStatusCode() { return statusCode; }
    public String getResponseBody() { return responseBody; }
}

// RateLimitException.java
package com.example.client.exception;

public class RateLimitException extends ApiException {
    private final long retryAfterSeconds;

    public RateLimitException(String message, String responseBody, long retryAfterSeconds) {
        super(message, 429, responseBody);
        this.retryAfterSeconds = retryAfterSeconds;
    }

    public long getRetryAfterSeconds() { return retryAfterSeconds; }
}
```

### 3. API Client

```java
// UserApiClient.java
package com.example.client;

import com.example.client.exception.ApiException;
import com.example.client.exception.RateLimitException;
import com.example.client.model.User;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.List;
import java.util.Optional;

public class UserApiClient {
    private static final Logger logger = LoggerFactory.getLogger(UserApiClient.class);

    private final HttpClient httpClient;
    private final ObjectMapper objectMapper;
    private final String baseUrl;
    private final String apiKey;

    public UserApiClient(String baseUrl, String apiKey) {
        this.baseUrl = baseUrl;
        this.apiKey = apiKey;

        this.httpClient = HttpClient.newBuilder()
            .version(HttpClient.Version.HTTP_2)
            .connectTimeout(Duration.ofSeconds(10))
            .followRedirects(HttpClient.Redirect.NORMAL)
            .build();

        this.objectMapper = new ObjectMapper();
        objectMapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }

    /**
     * Get all users
     */
    public List<User> getAllUsers() throws ApiException, IOException, InterruptedException {
        logger.info("Fetching all users");

        HttpRequest request = buildRequest()
            .uri(URI.create(baseUrl + "/users"))
            .GET()
            .build();

        HttpResponse<String> response = sendRequest(request);
        return objectMapper.readValue(response.body(), new TypeReference<List<User>>() {});
    }

    /**
     * Get user by ID
     */
    public Optional<User> getUser(String userId) throws ApiException, IOException, InterruptedException {
        logger.info("Fetching user: {}", userId);

        HttpRequest request = buildRequest()
            .uri(URI.create(baseUrl + "/users/" + userId))
            .GET()
            .build();

        try {
            HttpResponse<String> response = sendRequest(request);
            User user = objectMapper.readValue(response.body(), User.class);
            return Optional.of(user);

        } catch (ApiException e) {
            if (e.getStatusCode() == 404) {
                logger.warn("User not found: {}", userId);
                return Optional.empty();
            }
            throw e;
        }
    }

    /**
     * Create a new user
     */
    public User createUser(User user) throws ApiException, IOException, InterruptedException {
        logger.info("Creating user: {}", user.getName());

        String json = objectMapper.writeValueAsString(user);

        HttpRequest request = buildRequest()
            .uri(URI.create(baseUrl + "/users"))
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(json))
            .build();

        HttpResponse<String> response = sendRequest(request);
        User created = objectMapper.readValue(response.body(), User.class);

        logger.info("User created: {}", created.getId());
        return created;
    }

    /**
     * Update an existing user
     */
    public User updateUser(String userId, User user) throws ApiException, IOException, InterruptedException {
        logger.info("Updating user: {}", userId);

        String json = objectMapper.writeValueAsString(user);

        HttpRequest request = buildRequest()
            .uri(URI.create(baseUrl + "/users/" + userId))
            .header("Content-Type", "application/json")
            .PUT(HttpRequest.BodyPublishers.ofString(json))
            .build();

        HttpResponse<String> response = sendRequest(request);
        User updated = objectMapper.readValue(response.body(), User.class);

        logger.info("User updated: {}", updated.getId());
        return updated;
    }

    /**
     * Delete a user
     */
    public void deleteUser(String userId) throws ApiException, IOException, InterruptedException {
        logger.info("Deleting user: {}", userId);

        HttpRequest request = buildRequest()
            .uri(URI.create(baseUrl + "/users/" + userId))
            .DELETE()
            .build();

        sendRequest(request);
        logger.info("User deleted: {}", userId);
    }

    /**
     * Build a request with common headers
     */
    private HttpRequest.Builder buildRequest() {
        return HttpRequest.newBuilder()
            .timeout(Duration.ofSeconds(30))
            .header("Accept", "application/json")
            .header("X-API-Key", apiKey);
    }

    /**
     * Send request and handle errors
     */
    private HttpResponse<String> sendRequest(HttpRequest request)
            throws ApiException, IOException, InterruptedException {

        logger.debug("Sending {} request to {}", request.method(), request.uri());

        HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        logger.debug("Received response: status={}, bodyLength={}",
            response.statusCode(), response.body().length());

        handleErrorResponse(response);

        return response;
    }

    /**
     * Check for error responses and throw appropriate exceptions
     */
    private void handleErrorResponse(HttpResponse<String> response) throws ApiException {
        int status = response.statusCode();

        if (status >= 200 && status < 300) {
            return; // Success
        }

        String body = response.body();

        if (status == 429) {
            // Rate limited
            long retryAfter = response.headers()
                .firstValue("Retry-After")
                .map(Long::parseLong)
                .orElse(60L);

            throw new RateLimitException("Rate limit exceeded", body, retryAfter);
        }

        // Generic error
        String message = switch (status) {
            case 400 -> "Bad request";
            case 401 -> "Unauthorized - check your API key";
            case 403 -> "Forbidden - insufficient permissions";
            case 404 -> "Resource not found";
            case 500 -> "Internal server error";
            case 503 -> "Service unavailable";
            default -> "HTTP error: " + status;
        };

        throw new ApiException(message, status, body);
    }
}
```

### 4. Main Application

```java
// Main.java
package com.example.client;

import com.example.client.exception.ApiException;
import com.example.client.exception.RateLimitException;
import com.example.client.model.User;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.List;
import java.util.Optional;

public class Main {
    private static final Logger logger = LoggerFactory.getLogger(Main.class);

    public static void main(String[] args) {
        // Initialize client
        UserApiClient client = new UserApiClient(
            "https://api.example.com",
            "your-api-key-here"
        );

        try {
            // Create a user
            System.out.println("=== Creating User ===");
            User newUser = new User("Alice Johnson", "alice@example.com");
            User created = client.createUser(newUser);
            System.out.println("Created: " + created);
            System.out.println();

            // Get the user
            System.out.println("=== Getting User ===");
            Optional<User> retrieved = client.getUser(created.getId());
            retrieved.ifPresent(user -> System.out.println("Retrieved: " + user));
            System.out.println();

            // Update the user
            System.out.println("=== Updating User ===");
            created.setName("Alice Smith");
            User updated = client.updateUser(created.getId(), created);
            System.out.println("Updated: " + updated);
            System.out.println();

            // List all users
            System.out.println("=== Listing All Users ===");
            List<User> users = client.getAllUsers();
            users.forEach(user -> System.out.println("- " + user));
            System.out.println();

            // Delete the user
            System.out.println("=== Deleting User ===");
            client.deleteUser(created.getId());
            System.out.println("Deleted: " + created.getId());
            System.out.println();

            // Verify deletion
            System.out.println("=== Verifying Deletion ===");
            Optional<User> deleted = client.getUser(created.getId());
            System.out.println("User exists: " + deleted.isPresent());

        } catch (RateLimitException e) {
            logger.error("Rate limited! Retry after {} seconds", e.getRetryAfterSeconds());

        } catch (ApiException e) {
            logger.error("API error: {} (status={})", e.getMessage(), e.getStatusCode());
            logger.error("Response body: {}", e.getResponseBody());

        } catch (Exception e) {
            logger.error("Unexpected error", e);
        }
    }
}
```

This client demonstrates:
- **Clean API**: Simple methods for CRUD operations
- **Error handling**: Custom exceptions for different error scenarios
- **Logging**: Comprehensive logging at different levels
- **Retry logic**: Could easily add retry logic for 5xx errors
- **Type safety**: Strongly typed with generics
- **Resource management**: HttpClient is reused

## Common Pitfalls

### 1. Not Reusing HttpClient

```java
// BAD: Creating new client for each request
public String fetchData(String url) throws Exception {
    HttpClient client = HttpClient.newHttpClient();  // Expensive!
    HttpRequest request = HttpRequest.newBuilder().uri(URI.create(url)).build();
    return client.send(request, HttpResponse.BodyHandlers.ofString()).body();
}

// GOOD: Reuse client
private static final HttpClient CLIENT = HttpClient.newHttpClient();

public String fetchData(String url) throws Exception {
    HttpRequest request = HttpRequest.newBuilder().uri(URI.create(url)).build();
    return CLIENT.send(request, HttpResponse.BodyHandlers.ofString()).body();
}
```

### 2. Not Setting Timeouts

```java
// BAD: No timeout, could hang forever
HttpClient client = HttpClient.newHttpClient();

// GOOD: Always set timeouts
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(10))
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create(url))
    .timeout(Duration.ofSeconds(30))
    .build();
```

### 3. Ignoring HTTP Status Codes

```java
// BAD: Assuming success
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
return response.body();  // Could be an error message!

// GOOD: Check status first
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
if (response.statusCode() != 200) {
    throw new IOException("Request failed: " + response.statusCode());
}
return response.body();
```

### 4. Not Handling InterruptedException Properly

```java
// BAD: Swallowing interruption
try {
    return client.send(request, HttpResponse.BodyHandlers.ofString());
} catch (InterruptedException e) {
    return null;  // Thread interruption lost!
}

// GOOD: Restore interrupt status
try {
    return client.send(request, HttpResponse.BodyHandlers.ofString());
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();  // Restore interrupted status
    throw new RuntimeException("Request interrupted", e);
}
```

### 5. Loading Large Files into Memory

```java
// BAD: Loading entire file into memory
HttpResponse<byte[]> response = client.send(request, HttpResponse.BodyHandlers.ofByteArray());
// Out of memory for large files!

// GOOD: Stream to file
Path destination = Paths.get("large-file.bin");
HttpResponse<Path> response = client.send(request, HttpResponse.BodyHandlers.ofFile(destination));
```

## Pro Tips

### 1. Use HTTP/2 for Better Performance

```java
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)  // Faster, multiplexed
    .build();
```

### 2. Implement Circuit Breaker Pattern

```java
public class CircuitBreaker {
    private int failures = 0;
    private final int threshold = 5;
    private final long resetTimeout = 60000; // 1 minute
    private long lastFailureTime = 0;
    private boolean open = false;

    public <T> T execute(Supplier<T> operation) {
        if (open && System.currentTimeMillis() - lastFailureTime > resetTimeout) {
            open = false;
            failures = 0;
        }

        if (open) {
            throw new RuntimeException("Circuit breaker is OPEN");
        }

        try {
            T result = operation.get();
            failures = 0; // Reset on success
            return result;
        } catch (Exception e) {
            failures++;
            lastFailureTime = System.currentTimeMillis();

            if (failures >= threshold) {
                open = true;
            }
            throw e;
        }
    }
}
```

### 3. Add Request/Response Logging Interceptor

```java
public class LoggingClient {
    private static final Logger logger = LoggerFactory.getLogger(LoggingClient.class);
    private final HttpClient client;

    public LoggingClient() {
        this.client = HttpClient.newHttpClient();
    }

    public <T> HttpResponse<T> send(HttpRequest request, HttpResponse.BodyHandler<T> handler)
            throws IOException, InterruptedException {

        // Log request
        logger.info("→ {} {}", request.method(), request.uri());
        request.headers().map().forEach((key, values) ->
            logger.debug("  {}: {}", key, String.join(", ", values))
        );

        long start = System.currentTimeMillis();

        // Send request
        HttpResponse<T> response = client.send(request, handler);

        long duration = System.currentTimeMillis() - start;

        // Log response
        logger.info("← {} {} ({}ms)", response.statusCode(), request.uri(), duration);
        response.headers().map().forEach((key, values) ->
            logger.debug("  {}: {}", key, String.join(", ", values))
        );

        return response;
    }
}
```

### 4. Use Connection Pooling

The HttpClient automatically pools connections, but you can tune it:

```java
System.setProperty("jdk.httpclient.connectionPoolSize", "20");

HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)
    .build();
```

## Further Reading

- **HttpClient Documentation**: https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpClient.html
  Official Java HttpClient documentation

- **HTTP/2 in Java**: https://openjdk.org/groups/net/httpclient/intro.html
  Introduction to the modern HttpClient API

- **REST API Best Practices**: https://restfulapi.net/
  Comprehensive guide to REST API design

- **HTTP Status Codes**: https://httpstatuses.com/
  Complete list of HTTP status codes with explanations

## Summary

In this chapter, you learned:

- **The old way**: `HttpURLConnection` (and why we don't use it anymore)
- **The modern way**: `java.net.http.HttpClient` (Java 11+)
- **HTTP methods**: GET, POST, PUT, DELETE, PATCH
- **Request bodies**: String, byte array, file, form data
- **Response handling**: String, bytes, file, streaming
- **Async requests**: Using `sendAsync()` and `CompletableFuture`
- **Authentication**: Basic auth, Bearer tokens, API keys
- **Error handling**: Status codes, network errors, retries
- **Timeouts**: Connection and request timeouts
- **Mini-project**: Production-ready REST client

The modern HttpClient is a huge improvement over the old APIs. It's clean, powerful, and actually enjoyable to use. Whether you're building microservices, consuming third-party APIs, or just downloading files, the HttpClient has you covered.

Remember: Create one client, reuse it everywhere, always set timeouts, and handle errors properly!

## Up Next

In **Chapter 24: Design Patterns**, we'll learn the classic design patterns that every Java developer should know. Get ready for Singletons, Factories, Builders, and more!

---

**Navigation:**
- [Previous: Chapter 22 - JSON Processing](chapter-22-json-processing.md)
- [Next: Chapter 24 - Design Patterns](chapter-24-design-patterns.md)
- [Back to Part I Index](../README.md#part-i-java-fundamentals)
