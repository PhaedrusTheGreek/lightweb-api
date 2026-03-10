# LLM API

Invokes LLM capabilities. Currently exposes a single `chat` function that sends a message to the assistant.

Source: `packages/client-engine/src/services/llm-engine/api.ts`

---

### `chat(content)`

Send a chat message to the LLM assistant. Emits an `ExecuteSkillEvent` with `skillId: "chat"` into the pipeline.

| Param | Type | Description |
|-------|------|-------------|
| `content` | `string` | The message text to send to the assistant |

The assistant processes the message, may call tools (mint, display, skills), and dispatches response notes back through the pipeline.

**Note:** This function is not available in the script sandbox — it's used by internal services only. Scripts trigger LLM interaction via `skill({ skillId: "chat", context: { content } })`.
