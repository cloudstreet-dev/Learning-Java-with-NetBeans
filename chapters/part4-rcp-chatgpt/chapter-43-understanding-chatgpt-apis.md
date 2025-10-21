# Chapter 43: Understanding ChatGPT APIs

> "Any sufficiently advanced technology is indistinguishable from magic." — Arthur C. Clarke

Welcome to the brain surgery chapter! We're about to connect our NetBeans RCP application to one of the most powerful AI systems in existence: ChatGPT. It feels a bit like teaching our application to think—except instead of neurons, we're using HTTP requests.

In this chapter, we'll master the OpenAI ChatGPT API. We'll learn how to send requests, interpret responses, manage conversations, count tokens, handle errors, and avoid getting rate-limited into oblivion. By the end, you'll be ChatGPT API experts!

We'll cover:
- OpenAI API overview and authentication
- Chat completion API structure
- Models and their capabilities
- Token counting and costs
- Conversation management
- Error handling and retries
- Rate limiting strategies
- Building a robust API client

Let's decode the AI!

## OpenAI API Overview

The OpenAI API provides access to various AI models, including:
- **GPT-4**: Most capable, expensive
- **GPT-3.5-Turbo**: Fast, cheaper, good quality
- **GPT-4-Turbo**: Balance of capability and cost
- **Embeddings**: For semantic search
- **DALL-E**: Image generation
- **Whisper**: Speech to text

For ChatBeans, we'll focus on the **Chat Completions API** (GPT-3.5/GPT-4).

### API Endpoint

```
POST https://api.openai.com/v1/chat/completions
```

### Authentication

You need an API key from https://platform.openai.com/api-keys

```http
Authorization: Bearer sk-proj-...your-api-key...
```

**IMPORTANT**: Never hardcode API keys! Store them securely.

## Request Structure

A Chat Completions request looks like this:

```json
{
  "model": "gpt-3.5-turbo",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful coding assistant."
    },
    {
      "role": "user",
      "content": "Explain what a Java lambda expression is."
    }
  ],
  "temperature": 0.7,
  "max_tokens": 500,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0
}
```

### Message Roles

- **system**: Sets the assistant's behavior/personality
- **user**: Messages from the human
- **assistant**: Previous responses from ChatGPT

### Key Parameters

**model** (required):
- `gpt-3.5-turbo`: $0.002 per 1K tokens (fast, cheap)
- `gpt-4`: $0.03 per 1K input tokens, $0.06 output (smarter)
- `gpt-4-turbo`: $0.01 per 1K input, $0.03 output (balanced)

**temperature** (0.0 - 2.0):
- `0.0`: Deterministic, focused
- `0.7`: Balanced (default)
- `1.5+`: Creative, random

**max_tokens**:
- Maximum tokens in response
- Higher = longer responses = more cost

**top_p** (0.0 - 1.0):
- Alternative to temperature
- Controls diversity

**frequency_penalty** (-2.0 to 2.0):
- Reduce repetition
- Positive = less repetition

**presence_penalty** (-2.0 to 2.0):
- Encourage new topics
- Positive = more diverse topics

## Response Structure

The API responds with:

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-3.5-turbo-0613",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "A Java lambda expression is a concise way..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 45,
    "total_tokens": 70
  }
}
```

### Finish Reasons

- `stop`: Natural completion
- `length`: Hit max_tokens limit
- `content_filter`: Content policy violation
- `null`: Still generating (streaming)

### Usage Tracking

**prompt_tokens**: Tokens in your request
**completion_tokens**: Tokens in response
**total_tokens**: Sum (this is what you pay for!)

## Building the API Client

Let's create a robust ChatGPT client for ChatBeans!

### Dependencies

Add to `chatgpt-service/pom.xml`:

```xml
<dependencies>
    <!-- OpenAI Java Client -->
    <dependency>
        <groupId>com.theokanning.openai-gpt3-java</groupId>
        <artifactId>service</artifactId>
        <version>0.18.2</version>
    </dependency>

    <!-- HTTP Client -->
    <dependency>
        <groupId>com.squareup.okhttp3</groupId>
        <artifactId>okhttp</artifactId>
        <version>4.12.0</version>
    </dependency>

    <!-- JSON Processing -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.15.2</version>
    </dependency>

    <!-- Reactive Streams (for streaming) -->
    <dependency>
        <groupId>io.reactivex.rxjava3</groupId>
        <artifactId>rxjava</artifactId>
        <version>3.1.7</version>
    </dependency>
</dependencies>
```

### ChatGPT Service Interface

```java
package com.chatbeans.service;

import com.chatbeans.common.model.*;
import java.util.List;
import java.util.concurrent.CompletableFuture;

public interface ChatGPTService {

    /**
     * Send a message and get a response
     */
    CompletableFuture<ChatResponse> sendMessage(ChatRequest request);

    /**
     * Stream a response token by token
     */
    void streamMessage(ChatRequest request, StreamHandler handler);

    /**
     * Get available models
     */
    List<String> getAvailableModels();

    /**
     * Estimate token count for text
     */
    int estimateTokens(String text);

    /**
     * Calculate cost for token usage
     */
    double calculateCost(String model, int inputTokens, int outputTokens);

    /**
     * Check if API key is valid
     */
    boolean validateApiKey(String apiKey);
}
```

### Implementation

```java
package com.chatbeans.service.impl;

import com.chatbeans.common.model.*;
import com.chatbeans.service.ChatGPTService;
import com.theokanning.openai.completion.chat.*;
import com.theokanning.openai.service.OpenAiService;
import java.time.Duration;
import java.util.*;
import java.util.concurrent.CompletableFuture;
import org.openide.util.lookup.ServiceProvider;

@ServiceProvider(service = ChatGPTService.class)
public class OpenAIChatGPTService implements ChatGPTService {

    private OpenAiService service;
    private final String apiKey;

    public OpenAIChatGPTService() {
        // Load API key from secure storage
        this.apiKey = loadApiKey();
        initializeService();
    }

    private void initializeService() {
        if (apiKey != null && !apiKey.isEmpty()) {
            this.service = new OpenAiService(apiKey, Duration.ofSeconds(60));
        }
    }

    @Override
    public CompletableFuture<ChatResponse> sendMessage(ChatRequest request) {
        return CompletableFuture.supplyAsync(() -> {
            if (service == null) {
                throw new IllegalStateException("API key not configured");
            }

            // Build messages
            List<ChatMessage> messages = buildMessages(request);

            // Create completion request
            ChatCompletionRequest completionRequest = ChatCompletionRequest.builder()
                .model(request.getModel())
                .messages(messages)
                .temperature(request.getTemperature())
                .maxTokens(request.getMaxTokens())
                .topP(request.getTopP())
                .frequencyPenalty(request.getFrequencyPenalty())
                .presencePenalty(request.getPresencePenalty())
                .build();

            // Send request
            ChatCompletionResult result = service.createChatCompletion(completionRequest);

            // Convert to our model
            return convertResponse(result);
        });
    }

    @Override
    public void streamMessage(ChatRequest request, StreamHandler handler) {
        if (service == null) {
            handler.onError(new IllegalStateException("API key not configured"));
            return;
        }

        List<ChatMessage> messages = buildMessages(request);

        ChatCompletionRequest completionRequest = ChatCompletionRequest.builder()
            .model(request.getModel())
            .messages(messages)
            .temperature(request.getTemperature())
            .maxTokens(request.getMaxTokens())
            .stream(true)  // Enable streaming
            .build();

        handler.onStart();

        service.streamChatCompletion(completionRequest)
            .doOnError(handler::onError)
            .doOnComplete(handler::onComplete)
            .blockingForEach(chunk -> {
                ChatCompletionChoice choice = chunk.getChoices().get(0);
                String content = choice.getMessage().getContent();
                if (content != null) {
                    handler.onToken(content);
                }
            });
    }

    @Override
    public List<String> getAvailableModels() {
        return Arrays.asList(
            "gpt-3.5-turbo",
            "gpt-4",
            "gpt-4-turbo-preview"
        );
    }

    @Override
    public int estimateTokens(String text) {
        // Rough estimation: ~4 characters per token
        // For production, use tiktoken library
        return (int) Math.ceil(text.length() / 4.0);
    }

    @Override
    public double calculateCost(String model, int inputTokens, int outputTokens) {
        // Prices as of 2025-01 (check https://openai.com/pricing for current)
        double inputCost, outputCost;

        switch (model) {
            case "gpt-3.5-turbo":
                inputCost = 0.0005;   // per 1K tokens
                outputCost = 0.0015;
                break;
            case "gpt-4":
                inputCost = 0.03;
                outputCost = 0.06;
                break;
            case "gpt-4-turbo-preview":
                inputCost = 0.01;
                outputCost = 0.03;
                break;
            default:
                inputCost = 0.002;
                outputCost = 0.002;
        }

        double inputCostTotal = (inputTokens / 1000.0) * inputCost;
        double outputCostTotal = (outputTokens / 1000.0) * outputCost;

        return inputCostTotal + outputCostTotal;
    }

    @Override
    public boolean validateApiKey(String apiKey) {
        try {
            OpenAiService testService = new OpenAiService(apiKey, Duration.ofSeconds(10));
            testService.listModels();  // Simple API call
            return true;
        } catch (Exception e) {
            return false;
        }
    }

    private List<ChatMessage> buildMessages(ChatRequest request) {
        List<ChatMessage> messages = new ArrayList<>();

        // System message
        if (request.getSystemPrompt() != null) {
            messages.add(new ChatMessage("system", request.getSystemPrompt()));
        }

        // Conversation history
        for (com.chatbeans.common.model.ChatMessage msg : request.getConversationHistory()) {
            messages.add(new ChatMessage(msg.getRole(), msg.getContent()));
        }

        // Current user message
        messages.add(new ChatMessage("user", request.getUserMessage()));

        return messages;
    }

    private ChatResponse convertResponse(ChatCompletionResult result) {
        ChatCompletionChoice choice = result.getChoices().get(0);

        return new ChatResponse.Builder()
            .id(result.getId())
            .model(result.getModel())
            .content(choice.getMessage().getContent())
            .finishReason(choice.getFinishReason())
            .promptTokens(result.getUsage().getPromptTokens())
            .completionTokens(result.getUsage().getCompletionTokens())
            .totalTokens(result.getUsage().getTotalTokens())
            .build();
    }

    private String loadApiKey() {
        // Load from secure preferences
        // We'll implement this properly in the settings chapter
        return NbPreferences.forModule(OpenAIChatGPTService.class)
            .get("chatgpt.api.key", "");
    }
}
```

### Stream Handler Interface

```java
package com.chatbeans.service;

public interface StreamHandler {

    void onStart();

    void onToken(String token);

    void onComplete();

    void onError(Throwable error);
}
```

## Request/Response Models

Define our domain models:

```java
package com.chatbeans.common.model;

public class ChatRequest {

    private String model = "gpt-3.5-turbo";
    private String systemPrompt;
    private String userMessage;
    private List<ChatMessage> conversationHistory = new ArrayList<>();
    private double temperature = 0.7;
    private Integer maxTokens = 1000;
    private Double topP = 1.0;
    private Double frequencyPenalty = 0.0;
    private Double presencePenalty = 0.0;

    // Builder pattern
    public static class Builder {
        private ChatRequest request = new ChatRequest();

        public Builder model(String model) {
            request.model = model;
            return this;
        }

        public Builder systemPrompt(String prompt) {
            request.systemPrompt = prompt;
            return this;
        }

        public Builder userMessage(String message) {
            request.userMessage = message;
            return this;
        }

        public Builder conversationHistory(List<ChatMessage> history) {
            request.conversationHistory = history;
            return this;
        }

        public Builder temperature(double temperature) {
            request.temperature = temperature;
            return this;
        }

        public Builder maxTokens(int maxTokens) {
            request.maxTokens = maxTokens;
            return this;
        }

        public ChatRequest build() {
            if (request.userMessage == null || request.userMessage.isEmpty()) {
                throw new IllegalStateException("User message is required");
            }
            return request;
        }
    }

    // Getters
    public String getModel() { return model; }
    public String getSystemPrompt() { return systemPrompt; }
    public String getUserMessage() { return userMessage; }
    public List<ChatMessage> getConversationHistory() { return conversationHistory; }
    public double getTemperature() { return temperature; }
    public Integer getMaxTokens() { return maxTokens; }
    public Double getTopP() { return topP; }
    public Double getFrequencyPenalty() { return frequencyPenalty; }
    public Double getPresencePenalty() { return presencePenalty; }
}
```

```java
package com.chatbeans.common.model;

import java.time.LocalDateTime;

public class ChatResponse {

    private String id;
    private String model;
    private String content;
    private String finishReason;
    private int promptTokens;
    private int completionTokens;
    private int totalTokens;
    private LocalDateTime timestamp;

    public static class Builder {
        private ChatResponse response = new ChatResponse();

        public Builder id(String id) {
            response.id = id;
            return this;
        }

        public Builder model(String model) {
            response.model = model;
            return this;
        }

        public Builder content(String content) {
            response.content = content;
            return this;
        }

        public Builder finishReason(String reason) {
            response.finishReason = reason;
            return this;
        }

        public Builder promptTokens(int tokens) {
            response.promptTokens = tokens;
            return this;
        }

        public Builder completionTokens(int tokens) {
            response.completionTokens = tokens;
            return this;
        }

        public Builder totalTokens(int tokens) {
            response.totalTokens = tokens;
            return this;
        }

        public ChatResponse build() {
            response.timestamp = LocalDateTime.now();
            return response;
        }
    }

    // Getters
    public String getId() { return id; }
    public String getModel() { return model; }
    public String getContent() { return content; }
    public String getFinishReason() { return finishReason; }
    public int getPromptTokens() { return promptTokens; }
    public int getCompletionTokens() { return completionTokens; }
    public int getTotalTokens() { return totalTokens; }
    public LocalDateTime getTimestamp() { return timestamp; }

    public double getCost() {
        ChatGPTService service = Lookup.getDefault().lookup(ChatGPTService.class);
        return service.calculateCost(model, promptTokens, completionTokens);
    }
}
```

## Error Handling

APIs fail. Let's handle it gracefully:

```java
package com.chatbeans.service.error;

public class ChatGPTException extends RuntimeException {

    private final ErrorType type;
    private final int statusCode;

    public enum ErrorType {
        AUTHENTICATION,      // Invalid API key
        RATE_LIMIT,          // Too many requests
        INVALID_REQUEST,     // Malformed request
        SERVER_ERROR,        // OpenAI server error
        NETWORK_ERROR,       // Connection issues
        TIMEOUT,             // Request timeout
        UNKNOWN
    }

    public ChatGPTException(String message, ErrorType type) {
        super(message);
        this.type = type;
        this.statusCode = -1;
    }

    public ChatGPTException(String message, ErrorType type, int statusCode) {
        super(message);
        this.type = type;
        this.statusCode = statusCode;
    }

    public ChatGPTException(String message, ErrorType type, Throwable cause) {
        super(message, cause);
        this.type = type;
        this.statusCode = -1;
    }

    public ErrorType getType() {
        return type;
    }

    public int getStatusCode() {
        return statusCode;
    }

    public boolean isRetryable() {
        return type == ErrorType.RATE_LIMIT ||
               type == ErrorType.SERVER_ERROR ||
               type == ErrorType.NETWORK_ERROR ||
               type == ErrorType.TIMEOUT;
    }
}
```

Wrap API calls with error handling:

```java
private ChatResponse sendWithErrorHandling(ChatRequest request) {
    try {
        return sendMessage(request).get();

    } catch (ExecutionException e) {
        Throwable cause = e.getCause();

        if (cause instanceof HttpException) {
            HttpException httpEx = (HttpException) cause;
            int status = httpEx.statusCode;

            if (status == 401) {
                throw new ChatGPTException(
                    "Invalid API key",
                    ErrorType.AUTHENTICATION,
                    status
                );
            } else if (status == 429) {
                throw new ChatGPTException(
                    "Rate limit exceeded",
                    ErrorType.RATE_LIMIT,
                    status
                );
            } else if (status >= 500) {
                throw new ChatGPTException(
                    "OpenAI server error",
                    ErrorType.SERVER_ERROR,
                    status
                );
            } else {
                throw new ChatGPTException(
                    "Invalid request: " + httpEx.getMessage(),
                    ErrorType.INVALID_REQUEST,
                    status
                );
            }
        }

        throw new ChatGPTException(
            "Unknown error: " + cause.getMessage(),
            ErrorType.UNKNOWN,
            cause
        );

    } catch (TimeoutException e) {
        throw new ChatGPTException(
            "Request timeout",
            ErrorType.TIMEOUT
        );

    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new ChatGPTException(
            "Request interrupted",
            ErrorType.UNKNOWN,
            e
        );
    }
}
```

## Rate Limiting and Retries

Implement exponential backoff for rate limits:

```java
package com.chatbeans.service.retry;

import com.chatbeans.service.error.ChatGPTException;
import java.util.concurrent.TimeUnit;

public class RetryHandler {

    private final int maxRetries;
    private final long initialDelayMs;

    public RetryHandler(int maxRetries, long initialDelayMs) {
        this.maxRetries = maxRetries;
        this.initialDelayMs = initialDelayMs;
    }

    public <T> T executeWithRetry(RetryableOperation<T> operation) {
        int attempt = 0;
        long delay = initialDelayMs;

        while (true) {
            try {
                return operation.execute();

            } catch (ChatGPTException e) {
                if (!e.isRetryable() || attempt >= maxRetries) {
                    throw e;
                }

                attempt++;
                System.out.println("Retry attempt " + attempt + " after " + delay + "ms");

                try {
                    TimeUnit.MILLISECONDS.sleep(delay);
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new ChatGPTException(
                        "Interrupted during retry",
                        ChatGPTException.ErrorType.UNKNOWN,
                        ie
                    );
                }

                // Exponential backoff: 1s, 2s, 4s, 8s, 16s
                delay *= 2;
            }
        }
    }

    @FunctionalInterface
    public interface RetryableOperation<T> {
        T execute() throws ChatGPTException;
    }
}
```

Usage:

```java
RetryHandler retryHandler = new RetryHandler(5, 1000);

ChatResponse response = retryHandler.executeWithRetry(() -> {
    return sendMessage(request).get();
});
```

## Token Counting (Accurate)

For accurate token counting, use the tiktoken library:

```xml
<dependency>
    <groupId>com.knuddels</groupId>
    <artifactId>jtokkit</artifactId>
    <version>0.6.1</version>
</dependency>
```

```java
package com.chatbeans.service.tokens;

import com.knuddels.jtokkit.Encodings;
import com.knuddels.jtokkit.api.*;

public class TokenCounter {

    private final Encoding encoding;

    public TokenCounter(String model) {
        EncodingRegistry registry = Encodings.newDefaultEncodingRegistry();

        // Get encoding for model
        EncodingType encodingType = getEncodingType(model);
        this.encoding = registry.getEncoding(encodingType);
    }

    public int countTokens(String text) {
        return encoding.encode(text).size();
    }

    public int countMessagesTokens(List<ChatMessage> messages) {
        int total = 0;

        for (ChatMessage message : messages) {
            // Each message has overhead
            total += 4;  // <im_start>{role/name}\n{content}<im_end>\n

            total += countTokens(message.getRole());
            total += countTokens(message.getContent());
        }

        total += 2;  // assistant reply priming

        return total;
    }

    private EncodingType getEncodingType(String model) {
        if (model.startsWith("gpt-4")) {
            return EncodingType.CL100K_BASE;
        } else if (model.startsWith("gpt-3.5")) {
            return EncodingType.CL100K_BASE;
        }
        return EncodingType.CL100K_BASE;  // Default
    }
}
```

## Usage Tracking

Track API usage for cost monitoring:

```java
package com.chatbeans.service.usage;

import java.time.LocalDate;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class UsageTracker {

    private final Map<LocalDate, DailyUsage> dailyUsage = new ConcurrentHashMap<>();

    public void recordUsage(String model, int promptTokens, int completionTokens, double cost) {
        LocalDate today = LocalDate.now();

        dailyUsage.compute(today, (date, usage) -> {
            if (usage == null) {
                usage = new DailyUsage(date);
            }
            usage.addUsage(model, promptTokens, completionTokens, cost);
            return usage;
        });

        // Persist to database
        persistUsage();
    }

    public DailyUsage getUsageForDate(LocalDate date) {
        return dailyUsage.getOrDefault(date, new DailyUsage(date));
    }

    public double getTotalCostForMonth(int year, int month) {
        return dailyUsage.entrySet().stream()
            .filter(entry -> {
                LocalDate date = entry.getKey();
                return date.getYear() == year && date.getMonthValue() == month;
            })
            .mapToDouble(entry -> entry.getValue().getTotalCost())
            .sum();
    }

    public List<DailyUsage> getUsageHistory(int days) {
        LocalDate startDate = LocalDate.now().minusDays(days);

        return dailyUsage.entrySet().stream()
            .filter(entry -> !entry.getKey().isBefore(startDate))
            .map(Map.Entry::getValue)
            .sorted(Comparator.comparing(DailyUsage::getDate).reversed())
            .collect(Collectors.toList());
    }

    private void persistUsage() {
        // Save to database (implement in persistence layer)
    }

    public static class DailyUsage {
        private final LocalDate date;
        private int totalRequests = 0;
        private int totalPromptTokens = 0;
        private int totalCompletionTokens = 0;
        private double totalCost = 0.0;
        private final Map<String, ModelUsage> perModelUsage = new HashMap<>();

        public DailyUsage(LocalDate date) {
            this.date = date;
        }

        public void addUsage(String model, int promptTokens, int completionTokens, double cost) {
            totalRequests++;
            totalPromptTokens += promptTokens;
            totalCompletionTokens += completionTokens;
            totalCost += cost;

            perModelUsage.compute(model, (m, usage) -> {
                if (usage == null) {
                    usage = new ModelUsage(model);
                }
                usage.addUsage(promptTokens, completionTokens, cost);
                return usage;
            });
        }

        // Getters
        public LocalDate getDate() { return date; }
        public int getTotalRequests() { return totalRequests; }
        public int getTotalTokens() { return totalPromptTokens + totalCompletionTokens; }
        public double getTotalCost() { return totalCost; }
        public Map<String, ModelUsage> getPerModelUsage() { return perModelUsage; }
    }

    public static class ModelUsage {
        private final String model;
        private int requests = 0;
        private int promptTokens = 0;
        private int completionTokens = 0;
        private double cost = 0.0;

        public ModelUsage(String model) {
            this.model = model;
        }

        public void addUsage(int promptTokens, int completionTokens, double cost) {
            this.requests++;
            this.promptTokens += promptTokens;
            this.completionTokens += completionTokens;
            this.cost += cost;
        }

        // Getters
        public String getModel() { return model; }
        public int getRequests() { return requests; }
        public int getTotalTokens() { return promptTokens + completionTokens; }
        public double getCost() { return cost; }
    }
}
```

## Testing the API Client

Always test your API integration:

```java
package com.chatbeans.service;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class ChatGPTServiceTest {

    @Test
    void testSendMessage() {
        // Skip if no API key
        String apiKey = System.getenv("OPENAI_API_KEY");
        if (apiKey == null) {
            return;
        }

        ChatGPTService service = new OpenAIChatGPTService();

        ChatRequest request = new ChatRequest.Builder()
            .model("gpt-3.5-turbo")
            .userMessage("Say 'Hello, ChatBeans!' in exactly three words.")
            .maxTokens(50)
            .build();

        ChatResponse response = service.sendMessage(request).join();

        assertNotNull(response);
        assertNotNull(response.getContent());
        assertTrue(response.getTotalTokens() > 0);
        System.out.println("Response: " + response.getContent());
        System.out.println("Cost: $" + response.getCost());
    }

    @Test
    void testTokenEstimation() {
        ChatGPTService service = new OpenAIChatGPTService();

        String text = "Hello, world!";
        int tokens = service.estimateTokens(text);

        assertTrue(tokens > 0);
        assertTrue(tokens < 10);  // "Hello, world!" is about 3-4 tokens
    }

    @Test
    void testCostCalculation() {
        ChatGPTService service = new OpenAIChatGPTService();

        double cost = service.calculateCost("gpt-3.5-turbo", 1000, 500);

        assertTrue(cost > 0);
        assertTrue(cost < 0.01);  // Should be around $0.001-$0.002
    }
}
```

## Summary

We've mastered the ChatGPT API!

✅ **API Understanding**: Request/response structure
✅ **Authentication**: Secure API key handling
✅ **Models**: GPT-3.5, GPT-4 capabilities and costs
✅ **Service Implementation**: Robust API client
✅ **Error Handling**: Graceful failure management
✅ **Rate Limiting**: Exponential backoff retries
✅ **Token Counting**: Accurate token estimation
✅ **Usage Tracking**: Cost monitoring
✅ **Testing**: API integration tests

## Up Next

In **Chapter 44: Integrating ChatGPT**, we'll connect our API client to the ChatBeans UI, build the conversation manager, and create the chat interface!
