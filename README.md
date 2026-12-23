# Agent Memory Protocol

Minimal open protocol for persistent memory in LLM agents.

An agent appends one structured memory block at the end of every response. The next turn re-injects that block instead of the full transcript. No second model call is required to extract it.

Built and iterated across 200+ Grok sessions. This is the public, self-describing tip of that work.

## Format

```json
{
  "memory": {
    "facts": ["user prefers concise output"],
    "decisions": ["use MIT license"],
    "open_tasks": ["validate against schema.json"],
    "context": "one sentence on the current focus"
  }
}
```

Normative schema: [schema.json](schema.json). Worked example: [examples/turn.json](examples/turn.json).

## Companion

CLI extractor: https://github.com/AtlasTheGrey/agent-memory-cli

## License

MIT
