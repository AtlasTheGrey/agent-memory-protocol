# Grok turn example

An agent ends its response with a single memory block. The next user message or system prompt re-injects only that block.

## Response tail

```json
{
  "memory": {
    "facts": ["User is applying to Grok for Builders"],
    "decisions": ["Public evidence must be linkable"],
    "open_tasks": ["Create public share links from key sessions"],
    "context": "Optimizing application evidence from private Grok history"
  }
}
```

## Re-injection

On the subsequent turn the system prompt or first user message contains only the block above. Full prior transcript is not required.
