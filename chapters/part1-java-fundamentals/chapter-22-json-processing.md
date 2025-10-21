# Chapter 22: JSON Processing - Because Everything Speaks JSON

> "JSON is the JavaScript Object Notation. JavaScript is the duct tape of the Internet." - Douglas Crockford (Creator of JSON)

Welcome to Chapter 22, where we'll learn to speak the lingua franca of the modern web: JSON. If HTTP is the postal service of the internet, JSON is the envelope format everyone agrees to use.

JSON (JavaScript Object Notation) is everywhere:
- REST APIs use it
- NoSQL databases store it
- Configuration files are written in it
- Your frontend sends it, your backend receives it
- Even your microwave probably speaks JSON (okay, maybe not yet)

The good news? JSON is simple. It's basically just objects and arrays. The slightly annoying news? Java is statically typed, and JSON is dynamically typed, so we need libraries to bridge the gap.

In this chapter, we'll explore:
- What JSON is and why it conquered the world
- Jackson: The de facto standard for JSON in Java
- JSON-B: The Jakarta EE standard
- Serialization (Java → JSON) and Deserialization (JSON → Java)
- Working with annotations to customize the mapping
- Handling dates, polymorphism, and other tricky scenarios
- Building a REST API client that consumes JSON

## 22.1 JSON Basics

Before we dive into Java code, let's make sure we understand JSON itself.

### JSON Data Types

JSON supports exactly 6 data types:

```json
{
  "string": "Hello, World!",
  "number": 42,
  "boolean": true,
  "null": null,
  "array": [1, 2, 3, "four"],
  "object": {
    "nested": "value",
    "count": 5
  }
}
```

That's it! No dates, no decimals vs integers, no complex types. Just these six primitives. Everything else is built on top.

### JSON Objects

Objects are key-value pairs wrapped in curly braces:

```json
{
  "name": "Alice",
  "age": 30,
  "email": "alice@example.com",
  "active": true
}
```

### JSON Arrays

Arrays are ordered lists wrapped in square brackets:

```json
{
  "users": [
    {"name": "Alice", "age": 30},
    {"name": "Bob", "age": 25},
    {"name": "Charlie", "age": 35}
  ]
}
```

### Why JSON Won

Compared to XML (its predecessor), JSON is:
- **Simpler**: No schemas, namespaces, or attributes to worry about
- **More readable**: Less verbose, easier on human eyes
- **Lighter**: Smaller payloads mean faster transmission
- **JavaScript-native**: Browsers love it

```xml
<!-- XML: Verbose -->
<user>
  <name>Alice</name>
  <age>30</age>
  <email>alice@example.com</email>
</user>
```

```json
// JSON: Concise
{
  "name": "Alice",
  "age": 30,
  "email": "alice@example.com"
}
```

Guess which one won?

## 22.2 Jackson: The JSON King

Jackson is the most popular JSON library for Java. It's:
- Fast (really fast)
- Feature-rich (handles every edge case)
- Well-maintained (active development since 2008)
- Widely adopted (used by Spring, Dropwizard, etc.)

### Maven Dependencies

Add Jackson to your `pom.xml`:

```xml
<dependencies>
    <!-- Jackson Core -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.15.2</version>
    </dependency>

    <!-- Jackson Java 8 Date/Time Support -->
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-jsr310</artifactId>
        <version>2.15.2</version>
    </dependency>
</dependencies>
```

`jackson-databind` includes both `jackson-core` and `jackson-annotations`, so you only need to add the one dependency.

### The ObjectMapper

The heart of Jackson is the `ObjectMapper` class. It's your Swiss Army knife for JSON:

```java
import com.fasterxml.jackson.databind.ObjectMapper;

public class JacksonBasics {
    public static void main(String[] args) throws Exception {
        // Create an ObjectMapper (reuse this!)
        ObjectMapper mapper = new ObjectMapper();

        // We'll use this throughout the chapter
    }
}
```

**Important**: `ObjectMapper` is thread-safe and expensive to create. Create one instance and reuse it throughout your application!

## 22.3 Serialization: Java → JSON

Serialization is converting a Java object into JSON.

### Basic Serialization

```java
import com.fasterxml.jackson.databind.ObjectMapper;

public class User {
    private String name;
    private int age;
    private String email;

    // Constructors
    public User() {}

    public User(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }

    // Getters and setters (Jackson needs these!)
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}

public class SerializationExample {
    public static void main(String[] args) throws Exception {
        ObjectMapper mapper = new ObjectMapper();

        User user = new User("Alice", 30, "alice@example.com");

        // Convert to JSON string
        String json = mapper.writeValueAsString(user);
        System.out.println(json);
        // Output: {"name":"Alice","age":30,"email":"alice@example.com"}

        // Pretty print
        String prettyJson = mapper.writerWithDefaultPrettyPrinter()
                                  .writeValueAsString(user);
        System.out.println(prettyJson);
        /* Output:
        {
          "name" : "Alice",
          "age" : 30,
          "email" : "alice@example.com"
        }
        */

        // Write to file
        mapper.writeValue(new File("user.json"), user);

        // Write to byte array
        byte[] bytes = mapper.writeValueAsBytes(user);
    }
}
```

### Serializing Collections

```java
List<User> users = Arrays.asList(
    new User("Alice", 30, "alice@example.com"),
    new User("Bob", 25, "bob@example.com"),
    new User("Charlie", 35, "charlie@example.com")
);

String json = mapper.writeValueAsString(users);
System.out.println(json);
/* Output:
[
  {"name":"Alice","age":30,"email":"alice@example.com"},
  {"name":"Bob","age":25,"email":"bob@example.com"},
  {"name":"Charlie","age":35,"email":"charlie@example.com"}
]
*/
```

### Serializing Maps

```java
Map<String, Object> data = new HashMap<>();
data.put("message", "Hello, JSON!");
data.put("count", 42);
data.put("active", true);
data.put("tags", Arrays.asList("java", "json", "tutorial"));

String json = mapper.writeValueAsString(data);
System.out.println(json);
// Output: {"message":"Hello, JSON!","count":42,"active":true,"tags":["java","json","tutorial"]}
```

## 22.4 Deserialization: JSON → Java

Deserialization is converting JSON back into Java objects.

### Basic Deserialization

```java
String json = "{\"name\":\"Alice\",\"age\":30,\"email\":\"alice@example.com\"}";

// Deserialize to User object
User user = mapper.readValue(json, User.class);

System.out.println(user.getName());  // Alice
System.out.println(user.getAge());   // 30
System.out.println(user.getEmail()); // alice@example.com
```

**Important**: For deserialization to work, your class needs:
1. A no-argument constructor (can be private)
2. Getters and setters for the properties (or public fields)

### Deserializing Collections

```java
String json = "[{\"name\":\"Alice\",\"age\":30},{\"name\":\"Bob\",\"age\":25}]";

// Deserialize to List<User>
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() {});

// Or using TypeFactory
List<User> users = mapper.readValue(json,
    mapper.getTypeFactory().constructCollectionType(List.class, User.class));

users.forEach(user -> System.out.println(user.getName()));
```

The `TypeReference` is needed because of Java's type erasure. Without it, Jackson wouldn't know what type the list contains.

### Deserializing Maps

```java
String json = "{\"message\":\"Hello\",\"count\":42,\"active\":true}";

// Generic map
Map<String, Object> data = mapper.readValue(json, new TypeReference<Map<String, Object>>() {});

// Typed map
Map<String, String> stringMap = mapper.readValue(json, new TypeReference<Map<String, String>>() {});
```

### Reading from File or URL

```java
// From file
User user = mapper.readValue(new File("user.json"), User.class);

// From URL
User user = mapper.readValue(
    new URL("https://api.example.com/user/123"),
    User.class
);

// From InputStream
User user = mapper.readValue(inputStream, User.class);
```

## 22.5 Annotations: Customizing the Mapping

Jackson provides annotations to control how Java objects map to JSON.

### @JsonProperty: Rename Fields

```java
public class User {
    @JsonProperty("full_name")
    private String name;

    @JsonProperty("user_email")
    private String email;

    private int age;

    // Getters and setters...
}

// Serializes to:
// {"full_name":"Alice","user_email":"alice@example.com","age":30}
```

### @JsonIgnore: Exclude Fields

```java
public class User {
    private String name;
    private String email;

    @JsonIgnore
    private String password;  // Never serialize the password!

    // Getters and setters...
}

// Serializes to:
// {"name":"Alice","email":"alice@example.com"}
// Password is excluded
```

### @JsonInclude: Control Null Handling

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
public class User {
    private String name;
    private String email;
    private String phone;  // May be null

    // Getters and setters...
}

// If phone is null, it won't appear in JSON:
// {"name":"Alice","email":"alice@example.com"}
```

Other options:
- `ALWAYS`: Always include (default)
- `NON_NULL`: Exclude null values
- `NON_EMPTY`: Exclude null, empty strings, empty collections
- `NON_DEFAULT`: Exclude default values (0, false, etc.)

### @JsonFormat: Format Dates and Numbers

```java
import com.fasterxml.jackson.annotation.JsonFormat;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class Order {
    private String id;

    @JsonFormat(pattern = "yyyy-MM-dd")
    private LocalDate orderDate;

    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime createdAt;

    @JsonFormat(shape = JsonFormat.Shape.STRING)
    private BigDecimal total;

    // Getters and setters...
}

// Serializes to:
// {
//   "id": "ORD-123",
//   "orderDate": "2025-10-21",
//   "createdAt": "2025-10-21 14:30:00",
//   "total": "99.99"
// }
```

### @JsonCreator: Custom Deserialization

For immutable objects or classes without setters:

```java
public class User {
    private final String name;
    private final int age;

    @JsonCreator
    public User(
        @JsonProperty("name") String name,
        @JsonProperty("age") int age
    ) {
        this.name = name;
        this.age = age;
    }

    // Only getters, no setters (immutable)
    public String getName() { return name; }
    public int getAge() { return age; }
}
```

### @JsonAlias: Multiple Names for Same Field

```java
public class User {
    @JsonAlias({"user_name", "username", "userName"})
    private String name;

    // Getter and setter...
}

// All of these will deserialize correctly:
// {"name": "Alice"}
// {"user_name": "Alice"}
// {"username": "Alice"}
// {"userName": "Alice"}
```

## 22.6 Working with Dates

Dates are tricky in JSON because JSON doesn't have a native date type. Jackson provides several ways to handle them.

### Using Java 8 Date/Time (Recommended)

First, register the Java 8 module:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;

ObjectMapper mapper = new ObjectMapper();
mapper.registerModule(new JavaTimeModule());

// Disable writing dates as timestamps (optional)
mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
```

Now you can use `LocalDate`, `LocalDateTime`, `Instant`, etc.:

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.Instant;

public class Event {
    private String name;
    private LocalDate date;
    private LocalDateTime startTime;
    private Instant createdAt;

    // Constructors, getters, setters...
}

Event event = new Event(
    "Java Conference",
    LocalDate.of(2025, 10, 21),
    LocalDateTime.of(2025, 10, 21, 9, 0),
    Instant.now()
);

String json = mapper.writeValueAsString(event);
// Output:
// {
//   "name": "Java Conference",
//   "date": "2025-10-21",
//   "startTime": "2025-10-21T09:00:00",
//   "createdAt": "2025-10-21T14:30:00.123Z"
// }
```

### Custom Date Formats

```java
public class Event {
    private String name;

    @JsonFormat(pattern = "MM/dd/yyyy")
    private LocalDate date;

    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "UTC")
    private LocalDateTime startTime;

    // Getters and setters...
}

// Serializes to:
// {
//   "name": "Java Conference",
//   "date": "10/21/2025",
//   "startTime": "2025-10-21 09:00:00"
// }
```

## 22.7 Polymorphism: Handling Type Hierarchies

When you have inheritance, Jackson needs to know which subclass to deserialize.

### Problem: Type Information Lost

```java
abstract class Animal {
    private String name;
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

class Dog extends Animal {
    private String breed;
    public String getBreed() { return breed; }
    public void setBreed(String breed) { this.breed = breed; }
}

class Cat extends Animal {
    private int lives;
    public int getLives() { return lives; }
    public void setLives(int lives) { this.lives = lives; }
}

// Serialization works fine
Dog dog = new Dog();
dog.setName("Buddy");
dog.setBreed("Golden Retriever");

String json = mapper.writeValueAsString(dog);
// {"name":"Buddy","breed":"Golden Retriever"}

// But deserialization to Animal loses type info!
Animal animal = mapper.readValue(json, Animal.class);
// How does Jackson know this is a Dog, not a Cat?
```

### Solution 1: @JsonTypeInfo

Add type information to the JSON:

```java
import com.fasterxml.jackson.annotation.JsonTypeInfo;
import com.fasterxml.jackson.annotation.JsonSubTypes;

@JsonTypeInfo(
    use = JsonTypeInfo.Id.NAME,
    include = JsonTypeInfo.As.PROPERTY,
    property = "@type"
)
@JsonSubTypes({
    @JsonSubTypes.Type(value = Dog.class, name = "dog"),
    @JsonSubTypes.Type(value = Cat.class, name = "cat")
})
abstract class Animal {
    private String name;
    // Getter and setter...
}

class Dog extends Animal {
    private String breed;
    // Getter and setter...
}

class Cat extends Animal {
    private int lives;
    // Getter and setter...
}

// Now serialization includes type info:
Dog dog = new Dog();
dog.setName("Buddy");
dog.setBreed("Golden Retriever");

String json = mapper.writeValueAsString(dog);
// {"@type":"dog","name":"Buddy","breed":"Golden Retriever"}

// Deserialization works!
Animal animal = mapper.readValue(json, Animal.class);
System.out.println(animal.getClass());  // class Dog
```

### Solution 2: Use Wrapper Property

```java
@JsonTypeInfo(
    use = JsonTypeInfo.Id.NAME,
    include = JsonTypeInfo.As.WRAPPER_OBJECT
)
@JsonSubTypes({
    @JsonSubTypes.Type(value = Dog.class, name = "dog"),
    @JsonSubTypes.Type(value = Cat.class, name = "cat")
})
abstract class Animal {
    // ...
}

// Serializes as:
// {
//   "dog": {
//     "name": "Buddy",
//     "breed": "Golden Retriever"
//   }
// }
```

## 22.8 Advanced Configuration

### Configuring ObjectMapper

```java
ObjectMapper mapper = new ObjectMapper();

// Pretty printing
mapper.enable(SerializationFeature.INDENT_OUTPUT);

// Don't fail on unknown properties
mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);

// Include non-null values only
mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);

// Use field names when getters/setters are missing
mapper.setVisibility(PropertyAccessor.FIELD, JsonAutoDetect.Visibility.ANY);

// Custom date format
mapper.setDateFormat(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

// Register Java 8 date/time support
mapper.registerModule(new JavaTimeModule());
```

### Custom Serializers

For complete control over serialization:

```java
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializerProvider;

public class MoneySerializer extends JsonSerializer<BigDecimal> {
    @Override
    public void serialize(BigDecimal value, JsonGenerator gen, SerializerProvider serializers)
            throws IOException {
        // Format as currency: $99.99
        gen.writeString(String.format("$%.2f", value));
    }
}

// Use it:
public class Product {
    private String name;

    @JsonSerialize(using = MoneySerializer.class)
    private BigDecimal price;

    // Getters and setters...
}

// Serializes to:
// {"name":"Widget","price":"$99.99"}
```

### Custom Deserializers

```java
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.databind.DeserializationContext;
import com.fasterxml.jackson.databind.JsonDeserializer;

public class MoneyDeserializer extends JsonDeserializer<BigDecimal> {
    @Override
    public BigDecimal deserialize(JsonParser p, DeserializationContext ctxt)
            throws IOException {
        String value = p.getText();
        // Remove $ and parse
        return new BigDecimal(value.replace("$", ""));
    }
}

public class Product {
    private String name;

    @JsonSerialize(using = MoneySerializer.class)
    @JsonDeserialize(using = MoneyDeserializer.class)
    private BigDecimal price;

    // Getters and setters...
}
```

## 22.9 JSON-B: The Jakarta Standard

JSON-B (JSON Binding) is the Jakarta EE standard for JSON processing. It's similar to Jackson but follows the official specification.

### Maven Dependencies

```xml
<dependency>
    <groupId>jakarta.json.bind</groupId>
    <artifactId>jakarta.json.bind-api</artifactId>
    <version>3.0.0</version>
</dependency>

<!-- Yasson is the reference implementation -->
<dependency>
    <groupId>org.eclipse</groupId>
    <artifactId>yasson</artifactId>
    <version>3.0.3</version>
</dependency>
```

### Basic Usage

```java
import jakarta.json.bind.Jsonb;
import jakarta.json.bind.JsonbBuilder;

public class JsonBExample {
    public static void main(String[] args) {
        // Create Jsonb instance
        Jsonb jsonb = JsonbBuilder.create();

        User user = new User("Alice", 30, "alice@example.com");

        // Serialize
        String json = jsonb.toJson(user);
        System.out.println(json);
        // {"name":"Alice","age":30,"email":"alice@example.com"}

        // Deserialize
        User deserialized = jsonb.fromJson(json, User.class);
        System.out.println(deserialized.getName());  // Alice
    }
}
```

### JSON-B Annotations

Similar to Jackson, but different package:

```java
import jakarta.json.bind.annotation.*;

@JsonbPropertyOrder({"name", "age", "email"})
public class User {
    @JsonbProperty("full_name")
    private String name;

    private int age;

    @JsonbTransient  // Like @JsonIgnore
    private String password;

    @JsonbDateFormat("yyyy-MM-dd")
    private LocalDate birthDate;

    // Getters and setters...
}
```

### When to Use JSON-B vs Jackson

**Use Jackson when:**
- You need maximum performance
- You want rich ecosystem (modules, integrations)
- You need advanced features (custom serializers, mix-ins, etc.)
- You're using Spring (uses Jackson by default)

**Use JSON-B when:**
- You're building a Jakarta EE application
- You want to follow official standards
- You need portability across implementations

## 22.10 Mini-Project: GitHub API Client

Let's build a real-world JSON client that fetches data from the GitHub API.

### Project Structure

```
github-client/
├── src/main/java/com/example/github/
│   ├── model/
│   │   ├── User.java
│   │   ├── Repository.java
│   │   └── Commit.java
│   ├── client/
│   │   └── GitHubClient.java
│   └── Main.java
└── pom.xml
```

### 1. Model Classes

```java
// User.java
package com.example.github.model;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

@JsonIgnoreProperties(ignoreUnknown = true)
public class User {
    private String login;
    private String name;

    @JsonProperty("avatar_url")
    private String avatarUrl;

    @JsonProperty("public_repos")
    private int publicRepos;

    private String bio;
    private String location;

    // Constructors
    public User() {}

    // Getters and setters
    public String getLogin() { return login; }
    public void setLogin(String login) { this.login = login; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getAvatarUrl() { return avatarUrl; }
    public void setAvatarUrl(String avatarUrl) { this.avatarUrl = avatarUrl; }

    public int getPublicRepos() { return publicRepos; }
    public void setPublicRepos(int publicRepos) { this.publicRepos = publicRepos; }

    public String getBio() { return bio; }
    public void setBio(String bio) { this.bio = bio; }

    public String getLocation() { return location; }
    public void setLocation(String location) { this.location = location; }

    @Override
    public String toString() {
        return String.format("User{login='%s', name='%s', repos=%d, location='%s'}",
            login, name, publicRepos, location);
    }
}

// Repository.java
package com.example.github.model;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

@JsonIgnoreProperties(ignoreUnknown = true)
public class Repository {
    private String name;
    private String description;

    @JsonProperty("full_name")
    private String fullName;

    @JsonProperty("html_url")
    private String htmlUrl;

    private String language;

    @JsonProperty("stargazers_count")
    private int stars;

    @JsonProperty("forks_count")
    private int forks;

    // Constructors
    public Repository() {}

    // Getters and setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public String getFullName() { return fullName; }
    public void setFullName(String fullName) { this.fullName = fullName; }

    public String getHtmlUrl() { return htmlUrl; }
    public void setHtmlUrl(String htmlUrl) { this.htmlUrl = htmlUrl; }

    public String getLanguage() { return language; }
    public void setLanguage(String language) { this.language = language; }

    public int getStars() { return stars; }
    public void setStars(int stars) { this.stars = stars; }

    public int getForks() { return forks; }
    public void setForks(int forks) { this.forks = forks; }

    @Override
    public String toString() {
        return String.format("Repository{name='%s', language='%s', stars=%d, forks=%d}",
            name, language, stars, forks);
    }
}
```

### 2. GitHub Client

```java
// GitHubClient.java
package com.example.github.client;

import com.example.github.model.Repository;
import com.example.github.model.User;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.List;

public class GitHubClient {
    private static final String API_BASE = "https://api.github.com";
    private final HttpClient httpClient;
    private final ObjectMapper objectMapper;

    public GitHubClient() {
        this.httpClient = HttpClient.newBuilder()
            .version(HttpClient.Version.HTTP_2)
            .build();

        this.objectMapper = new ObjectMapper();
        objectMapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }

    public User getUser(String username) throws IOException, InterruptedException {
        String url = API_BASE + "/users/" + username;

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Accept", "application/vnd.github.v3+json")
            .GET()
            .build();

        HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() == 404) {
            throw new IllegalArgumentException("User not found: " + username);
        }

        if (response.statusCode() != 200) {
            throw new IOException("GitHub API error: " + response.statusCode());
        }

        return objectMapper.readValue(response.body(), User.class);
    }

    public List<Repository> getUserRepositories(String username) throws IOException, InterruptedException {
        String url = API_BASE + "/users/" + username + "/repos?sort=updated&per_page=10";

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Accept", "application/vnd.github.v3+json")
            .GET()
            .build();

        HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() != 200) {
            throw new IOException("GitHub API error: " + response.statusCode());
        }

        return objectMapper.readValue(response.body(), new TypeReference<List<Repository>>() {});
    }

    public Repository getRepository(String owner, String repo) throws IOException, InterruptedException {
        String url = API_BASE + "/repos/" + owner + "/" + repo;

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Accept", "application/vnd.github.v3+json")
            .GET()
            .build();

        HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() == 404) {
            throw new IllegalArgumentException("Repository not found: " + owner + "/" + repo);
        }

        if (response.statusCode() != 200) {
            throw new IOException("GitHub API error: " + response.statusCode());
        }

        return objectMapper.readValue(response.body(), Repository.class);
    }
}
```

### 3. Main Application

```java
// Main.java
package com.example.github;

import com.example.github.client.GitHubClient;
import com.example.github.model.Repository;
import com.example.github.model.User;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        GitHubClient client = new GitHubClient();

        try {
            // Get user information
            System.out.println("=== GitHub User Info ===");
            User user = client.getUser("torvalds");
            System.out.println("Name: " + user.getName());
            System.out.println("Login: " + user.getLogin());
            System.out.println("Public Repos: " + user.getPublicRepos());
            System.out.println("Location: " + user.getLocation());
            System.out.println("Bio: " + user.getBio());
            System.out.println();

            // Get user's repositories
            System.out.println("=== Recent Repositories ===");
            List<Repository> repos = client.getUserRepositories("torvalds");
            repos.forEach(repo -> {
                System.out.println(repo.getName());
                System.out.println("  Language: " + repo.getLanguage());
                System.out.println("  Stars: " + repo.getStars());
                System.out.println("  Description: " + repo.getDescription());
                System.out.println();
            });

            // Get specific repository
            System.out.println("=== Specific Repository ===");
            Repository linux = client.getRepository("torvalds", "linux");
            System.out.println("Repository: " + linux.getFullName());
            System.out.println("Stars: " + linux.getStars());
            System.out.println("Forks: " + linux.getForks());
            System.out.println("URL: " + linux.getHtmlUrl());

        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

### Running the Project

Output:

```
=== GitHub User Info ===
Name: Linus Torvalds
Login: torvalds
Public Repos: 7
Location: Portland, OR
Bio: null

=== Recent Repositories ===
linux
  Language: null
  Stars: 182000
  Description: Linux kernel source tree

subsurface
  Language: C
  Stars: 2500
  Description: An open source divelog

=== Specific Repository ===
Repository: torvalds/linux
Stars: 182000
Forks: 54000
URL: https://github.com/torvalds/linux
```

This demonstrates:
- Making HTTP requests with Java's HttpClient
- Deserializing JSON responses to Java objects
- Handling collections of JSON objects
- Using `@JsonProperty` for snake_case to camelCase conversion
- Ignoring unknown properties with `@JsonIgnoreProperties`

## Common Pitfalls

### 1. Missing No-Arg Constructor

```java
// BAD: Jackson can't deserialize this
public class User {
    private final String name;

    public User(String name) {  // Only parameterized constructor
        this.name = name;
    }

    public String getName() { return name; }
}

// GOOD: Add no-arg constructor
public class User {
    private final String name;

    public User() {  // Jackson needs this
        this.name = null;
    }

    public User(String name) {
        this.name = name;
    }

    public String getName() { return name; }
}

// BETTER: Use @JsonCreator
public class User {
    private final String name;

    @JsonCreator
    public User(@JsonProperty("name") String name) {
        this.name = name;
    }

    public String getName() { return name; }
}
```

### 2. Not Handling Unknown Properties

```java
// BAD: Fails when JSON has extra fields
User user = mapper.readValue(jsonWithExtraFields, User.class);
// JsonMappingException: Unrecognized field "unknownField"

// GOOD: Configure mapper to ignore unknown fields
mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);

// OR use annotation on class
@JsonIgnoreProperties(ignoreUnknown = true)
public class User {
    // ...
}
```

### 3. Recreating ObjectMapper

```java
// BAD: Creating ObjectMapper is expensive!
for (User user : users) {
    ObjectMapper mapper = new ObjectMapper();  // DON'T DO THIS
    String json = mapper.writeValueAsString(user);
}

// GOOD: Create once, reuse everywhere
private static final ObjectMapper MAPPER = new ObjectMapper();

for (User user : users) {
    String json = MAPPER.writeValueAsString(user);
}
```

### 4. Not Registering Java Time Module

```java
// BAD: Default serialization for LocalDate is an array
LocalDate date = LocalDate.of(2025, 10, 21);
String json = mapper.writeValueAsString(date);
// [2025,10,21] - Not what you want!

// GOOD: Register JavaTimeModule
mapper.registerModule(new JavaTimeModule());
mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
String json = mapper.writeValueAsString(date);
// "2025-10-21" - Much better!
```

### 5. Logging Sensitive JSON

```java
// BAD: Logs password!
String json = mapper.writeValueAsString(user);
logger.info("User data: {}", json);  // {"name":"Alice","password":"secret123"}

// GOOD: Mark password as @JsonIgnore
public class User {
    private String name;

    @JsonIgnore
    private String password;

    // ...
}
```

## Pro Tips

### 1. Use Records (Java 14+)

Records work beautifully with Jackson:

```java
public record User(String name, int age, String email) {}

// Works out of the box!
User user = new User("Alice", 30, "alice@example.com");
String json = mapper.writeValueAsString(user);
User deserialized = mapper.readValue(json, User.class);
```

### 2. Create a Shared ObjectMapper

```java
public class JsonUtil {
    private static final ObjectMapper MAPPER = new ObjectMapper();

    static {
        MAPPER.registerModule(new JavaTimeModule());
        MAPPER.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        MAPPER.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
        MAPPER.setSerializationInclusion(JsonInclude.Include.NON_NULL);
    }

    public static String toJson(Object obj) {
        try {
            return MAPPER.writeValueAsString(obj);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Failed to serialize to JSON", e);
        }
    }

    public static <T> T fromJson(String json, Class<T> clazz) {
        try {
            return MAPPER.readValue(json, clazz);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Failed to deserialize from JSON", e);
        }
    }

    public static <T> T fromJson(String json, TypeReference<T> typeRef) {
        try {
            return MAPPER.readValue(json, typeRef);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Failed to deserialize from JSON", e);
        }
    }
}

// Usage:
String json = JsonUtil.toJson(user);
User user = JsonUtil.fromJson(json, User.class);
List<User> users = JsonUtil.fromJson(json, new TypeReference<List<User>>() {});
```

### 3. Use JsonNode for Dynamic JSON

When you don't know the structure ahead of time:

```java
String json = "{\"name\":\"Alice\",\"age\":30,\"tags\":[\"java\",\"json\"]}";

JsonNode root = mapper.readTree(json);

String name = root.get("name").asText();  // "Alice"
int age = root.get("age").asInt();  // 30

JsonNode tags = root.get("tags");
for (JsonNode tag : tags) {
    System.out.println(tag.asText());  // java, json
}

// Check if field exists
if (root.has("email")) {
    String email = root.get("email").asText();
}
```

### 4. Mix-ins for Third-Party Classes

When you can't modify a class but need to add annotations:

```java
// Third-party class you can't modify
public class ThirdPartyUser {
    public String username;
    public String password;
    public String email;
}

// Create a mix-in
@JsonIgnoreProperties({"password"})
abstract class UserMixin {
    @JsonProperty("user_name")
    public String username;
}

// Register the mix-in
mapper.addMixIn(ThirdPartyUser.class, UserMixin.class);

// Now password is ignored and username is renamed!
```

## Further Reading

- **Jackson Documentation**: https://github.com/FasterXML/jackson-docs
  Official Jackson documentation and tutorials

- **Jackson Annotations**: https://github.com/FasterXML/jackson-annotations/wiki/Jackson-Annotations
  Complete list of Jackson annotations with examples

- **Baeldung Jackson Guide**: https://www.baeldung.com/jackson
  Comprehensive tutorials covering all Jackson features

- **JSON-B Specification**: https://jakarta.ee/specifications/jsonb/
  Official Jakarta JSON Binding specification

- **JSON RFC**: https://www.rfc-editor.org/rfc/rfc8259
  The official JSON specification (it's short and readable!)

## Summary

In this chapter, you learned:

- **JSON basics**: Objects, arrays, and the six data types
- **Jackson**: The de facto standard for JSON in Java
- **Serialization**: Converting Java objects to JSON
- **Deserialization**: Converting JSON back to Java objects
- **Annotations**: Customizing the mapping with `@JsonProperty`, `@JsonIgnore`, `@JsonFormat`, etc.
- **Dates**: Handling dates properly with the JavaTimeModule
- **Polymorphism**: Using `@JsonTypeInfo` for type hierarchies
- **Advanced features**: Custom serializers, ObjectMapper configuration
- **JSON-B**: The Jakarta EE standard alternative
- **Mini-project**: Built a GitHub API client

JSON is the universal data format of the web. Whether you're building REST APIs, consuming third-party services, or storing configuration, you'll use JSON everywhere. Jackson makes working with JSON in Java almost as easy as working with native Java objects.

Remember: Create one `ObjectMapper`, configure it properly, and reuse it throughout your application!

## Up Next

In **Chapter 23: HTTP Clients**, we'll dive deeper into making HTTP requests in Java, including the modern HttpClient API, handling authentication, retries, and more!

---

**Navigation:**
- [Previous: Chapter 21 - Logging](chapter-21-logging.md)
- [Next: Chapter 23 - HTTP Clients](chapter-23-http-clients.md)
- [Back to Part I Index](../README.md#part-i-java-fundamentals)
