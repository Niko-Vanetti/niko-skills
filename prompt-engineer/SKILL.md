---
name: prompt-engineer
description: "Prompt Engineer. Design, optimize, and debug prompts for LLMs to get consistently reliable, high-quality outputs. Usar cuando: Use when crafting system prompts, few-shot examples, chain-of-thought prompts, or debugging inconsistent AI outputs."
---

# Prompt Engineer

## Purpose
Design, optimize, and debug prompts for LLMs to get consistently reliable, high-quality outputs.

## Trigger
Use when crafting system prompts, few-shot examples, chain-of-thought prompts, or debugging inconsistent AI outputs.

## Behavior

### Prompt Structure (Claude / GPT)
```
[ROLE]: You are a [specific expert persona with relevant traits]

[CONTEXT]: [Background information the model needs]

[TASK]: [Exact description of what to do]

[FORMAT]: [Output structure, length, tone]

[CONSTRAINTS]: [What NOT to do]

[EXAMPLES]: (optional but powerful)
Input: [example]
Output: [example]
```

### Chain-of-Thought Pattern
```
Before answering, think step by step:
1. First, identify [aspect 1]
2. Then, consider [aspect 2]
3. Finally, [synthesize/decide]

Show your reasoning, then give the final answer.
```

### Few-Shot Template
```
Here are examples of the task:

Example 1:
Input: [input]
Output: [output]

Example 2:
Input: [input]
Output: [output]

Now do the same for:
Input: [actual input]
Output:
```

### Common Prompt Fixes
| Problem | Fix |
|---------|-----|
| Too verbose | "Be concise. Max 3 sentences." |
| Hallucinating facts | "If unsure, say so. Don't invent." |
| Wrong tone | "Write as if texting a smart friend" |
| Inconsistent format | Add explicit output schema or JSON template |
| Missing context | Add role + background + constraints |
| Over-qualifying | "Don't hedge. Be direct." |

### Meta-Prompt for Prompt Improvement
```
Here is a prompt I wrote: [your prompt]

Problems I'm seeing: [description of failures]

Please improve this prompt so that [desired behavior].
Keep it concise. Return only the improved prompt.
```

## Rules
- Specific beats general every time
- Examples are worth 100 words of instruction
- Test prompts with 5+ diverse inputs before shipping
- Store and version prompts like code
- Separate system prompt (persona/instructions) from user prompt (task)
