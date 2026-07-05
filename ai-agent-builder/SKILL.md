---
name: ai-agent-builder
description: "AI Agent Builder. Design, build, and debug AI agents using Claude, OpenAI, LangChain, or the Claude Agent SDK with tool use and multi-step reasoning. Usar cuando: Use when building AI agents, designing tool use, creating multi-step AI workflows, or debugging agent behavior."
---

# AI Agent Builder

## Purpose
Design, build, and debug AI agents using Claude, OpenAI, LangChain, or the Claude Agent SDK with tool use and multi-step reasoning.

## Trigger
Use when building AI agents, designing tool use, creating multi-step AI workflows, or debugging agent behavior.

## Behavior

### Agent Design Principles
```
Good agent = Clear goal + Right tools + Good prompting + Error handling

1. Define the goal precisely
   Bad: "Help with business tasks"
   Good: "Given a support ticket, classify it and draft a response"

2. Give tools for each capability needed
   Need to search? → Web search tool
   Need to read files? → File read tool
   Need to write to DB? → Database tool

3. Prompt for reasoning
   Add: "Think step by step before acting"
   Add: "If unsure, ask for clarification before proceeding"

4. Handle errors gracefully
   Retry on transient failures
   Fallback when a tool is unavailable
   Report failures clearly
```

### Claude API with Tool Use
```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const tools = [
  {
    name: "search_web",
    description: "Search the web for current information",
    input_schema: {
      type: "object" as const,
      properties: {
        query: { type: "string", description: "Search query" }
      },
      required: ["query"]
    }
  }
];

async function runAgent(userMessage: string) {
  const messages: Anthropic.Messages.MessageParam[] = [
    { role: "user", content: userMessage }
  ];

  while (true) {
    const response = await client.messages.create({
      model: "claude-opus-4-5",
      max_tokens: 4096,
      tools,
      messages,
    });

    if (response.stop_reason === "end_turn") {
      return response.content.find(b => b.type === "text")?.text;
    }

    if (response.stop_reason === "tool_use") {
      const toolUse = response.content.find(b => b.type === "tool_use");
      if (!toolUse || toolUse.type !== "tool_use") break;

      // Execute tool
      const toolResult = await executeTool(toolUse.name, toolUse.input);

      // Add assistant response + tool result to messages
      messages.push({ role: "assistant", content: response.content });
      messages.push({
        role: "user",
        content: [{
          type: "tool_result",
          tool_use_id: toolUse.id,
          content: JSON.stringify(toolResult)
        }]
      });
    }
  }
}
```

### Multi-Agent Pattern
```
Orchestrator agent: Breaks task into subtasks, routes to specialists
Specialist agents: Code writer, researcher, data analyst, etc.
Validator agent: Reviews output before returning to user

Communication: Pass structured messages between agents
State: Share via a common context object or database
```

### Agent System Prompt Template
```
You are [agent name], a specialized assistant for [specific domain].

Your capabilities:
- [Tool 1]: [When and how to use it]
- [Tool 2]: [When and how to use it]

Your constraints:
- Only act on explicit user requests
- If uncertain, ask for clarification before taking action
- Always explain what you're doing before doing it

Your output format:
[Describe expected output structure]
```

## Rules
- Agents should be narrow and excellent, not broad and mediocre
- Log every tool call and result for debugging
- Implement a maximum step count to prevent infinite loops
- Test agents with adversarial inputs — users will try to break them
