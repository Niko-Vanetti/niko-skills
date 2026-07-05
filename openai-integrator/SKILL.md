---
name: openai-integrator
description: "OpenAI / LLM API Integrator. Build production-grade LLM integrations: chat completions, function calling, embeddings, streaming, and RAG systems. Usar cuando: Use when integrating OpenAI API, Claude API, or other LLMs into applications."
---

# OpenAI / LLM API Integrator

## Purpose
Build production-grade LLM integrations: chat completions, function calling, embeddings, streaming, and RAG systems.

## Trigger
Use when integrating OpenAI API, Claude API, or other LLMs into applications.

## Behavior

### Chat Completion (OpenAI)
```typescript
import OpenAI from "openai";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// Standard completion
const response = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "Explain quantum entanglement simply." }
  ],
  max_tokens: 500,
  temperature: 0.7,
});
const text = response.choices[0].message.content;

// Streaming
const stream = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Tell me a story" }],
  stream: true,
});
for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || "");
}
```

### Function Calling / Tool Use
```typescript
const tools = [{
  type: "function" as const,
  function: {
    name: "get_weather",
    description: "Get current weather for a city",
    parameters: {
      type: "object",
      properties: {
        city: { type: "string", description: "City name" },
        unit: { type: "string", enum: ["celsius", "fahrenheit"] }
      },
      required: ["city"]
    }
  }
}];

const response = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "What's the weather in Paris?" }],
  tools,
  tool_choice: "auto",
});

// Handle tool calls
const toolCall = response.choices[0].message.tool_calls?.[0];
if (toolCall?.function.name === "get_weather") {
  const args = JSON.parse(toolCall.function.arguments);
  const weather = await getWeather(args.city, args.unit);
  // Continue conversation with tool result
}
```

### Embeddings + Vector Search (RAG)
```typescript
// Create embedding
const embedding = await openai.embeddings.create({
  model: "text-embedding-3-small",
  input: "Your text here",
});
const vector = embedding.data[0].embedding; // 1536 dimensions

// Simple cosine similarity
function cosineSimilarity(a: number[], b: number[]): number {
  const dot = a.reduce((sum, val, i) => sum + val * b[i], 0);
  const magA = Math.sqrt(a.reduce((sum, val) => sum + val * val, 0));
  const magB = Math.sqrt(b.reduce((sum, val) => sum + val * val, 0));
  return dot / (magA * magB);
}
```

### Cost Optimization
| Strategy | Savings |
|----------|---------|
| Use gpt-4o-mini vs gpt-4o | ~95% cost reduction |
| Cache responses for identical prompts | 50-90% reduction |
| Limit max_tokens appropriately | 20-50% reduction |
| Batch embedding requests | 50% reduction |
| Use prompt caching (Anthropic) | 90% on cached prefixes |

## Rules
- Always set max_tokens to prevent runaway costs
- Use streaming for any response > 200 tokens (better UX)
- Cache embeddings — never re-embed the same text
- Store API keys only in environment variables, never in code
- Implement retry logic with exponential backoff for rate limits
