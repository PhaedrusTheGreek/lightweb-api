# Client Engine API Reference

The client engine exposes three typed API namespaces for creating actions. These are used by **scripts** (sandboxed rule engine), **LLM tools**, and **internal services**.

**New here?** Start with the [Configuration Guide](guide.md) for a friendly walkthrough with real-life examples.

## API Namespaces

| Namespace | Purpose | Source |
|-----------|---------|--------|
| [`mint.*`](mint.md) | Create ActivityPub activities (notes, follows, likes, etc.) | `services/activity-mint/api.ts` |
| [`display.*`](display.md) | Push content to the user's screen | `services/display/api.ts` |
| [`llm.*`](llm.md) | Invoke LLM capabilities | `services/llm-engine/api.ts` |

## Scripting Language

Scripts run in a sandboxed AST interpreter with access to `mint.*`, `display.*`, and `skill()`.

See the [Scripting Language Reference](scripting.md) for the full language spec, including available globals, operators, methods, and execution limits.

## Common Types

### MintOptions

Shared options for most mint operations:

```
context?    : string           — Page URI this activity belongs to
to?         : string[]         — Primary audience actor URIs
cc?         : string[]         — Secondary audience actor URIs
audience?   : "public" | "private" — Visibility (defaults to public)
ephemeral?  : boolean          — If true, skip persistence
```

### APObject

ActivityPub object — the universal content wrapper. Key fields:

```
id          : string           — Globally unique URI (empty string for server-generated)
type        : string           — Object type (Note, Page, Article, etc.)
name?       : string           — Display name / title
content?    : string           — Main body content (HTML allowed)
attributedTo? : string         — Actor URI who created this object
context?    : string           — Page URI this object belongs to
inReplyTo?  : string           — URI of the object this replies to
```

See `packages/types/src/activities.ts` for the full type definition.
