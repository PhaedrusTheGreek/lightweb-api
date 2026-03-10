# Scripting Language Reference

Scripts run in a sandboxed AST interpreter. They receive an input event and produce actions by calling the `mint.*`, `display.*`, and `skill()` APIs.

Source: `packages/client-engine/src/services/rule-engine/script/`

---

## Script Structure

A script is a JavaScript-like body (no imports, no async/await). It receives `event` as a frozen global and calls API functions to produce side effects.

```js
// event is always available
const obj = event.activity.object
if (obj.type === "Note" && obj.context.includes("/robot")) {
  skill({ skillId: "chat", context: { content: obj.content } })
}
```

## Available Globals

| Global | Type | Description |
|--------|------|-------------|
| `event` | `PipelineInputEvent` | The input event (frozen, read-only) |
| `mint` | object | [Mint API](mint.md) namespace |
| `display` | object | [Display API](display.md) namespace |
| `skill` | function | Invoke an LLM skill |

### `skill(params)`

Delegates a task to the LLM engine.

| Param | Type | Description |
|-------|------|-------------|
| `params.skillId` | `string` | Skill identifier (e.g. `"chat"`) |
| `params.context` | `object?` | Arbitrary context passed to the skill |

```js
skill({ skillId: "chat", context: { content: "Hello" } })
```

---

## Available Static Objects

| Object | Methods |
|--------|---------|
| `Object` | `keys`, `values`, `entries`, `assign`, `fromEntries` |
| `JSON` | `parse`, `stringify` |
| `Math` | `min`, `max`, `floor`, `ceil`, `round`, `abs` |

---

## Allowed Instance Methods

### Array Methods

`map`, `filter`, `reduce`, `find`, `some`, `every`, `includes`, `flat`, `flatMap`, `concat`, `slice`, `join`, `indexOf`, `forEach`

### String Methods

`toLowerCase`, `toUpperCase`, `trim`, `trimStart`, `trimEnd`, `split`, `startsWith`, `endsWith`, `includes`, `replace`, `replaceAll`, `slice`, `substring`, `indexOf`, `padStart`, `padEnd`, `repeat`, `charAt`, `charCodeAt`, `match`

### Properties

`length` (on arrays and strings)

---

## Allowed Syntax

### Supported Constructs

| Category | Constructs |
|----------|-----------|
| Variables | `const`, `let`, `var` |
| Literals | strings, numbers, booleans, template literals |
| Data | object literals, array literals, spread (`...`) |
| Operators | `===`, `!==`, `==`, `!=`, `<`, `>`, `<=`, `>=`, `+`, `-`, `*`, `/`, `%`, `in`, `typeof` |
| Logic | `&&`, `\|\|`, `??`, `!`, ternary (`? :`) |
| Control | `if`/`else`, `return` |
| Functions | arrow functions (`=>`) |
| Access | member access (`.`, `[]`), assignment |

### Not Supported

`for`, `while`, `switch`, `class`, `async/await`, `import`, `try/catch`, `new`, `delete`, `void`, `yield`, regular function declarations

---

## Execution Limits

| Limit | Value | Description |
|-------|-------|-------------|
| Max steps | 10,000 | Total AST node evaluations per script |
| Max actions | 50 | Total API calls (mint + display + skill) per script |

Exceeding either limit throws an error and halts the script.

---

## Blocked Identifiers

These globals are blocked for security:

`eval`, `Function`, `require`, `import`, `process`, `globalThis`, `global`, `window`, `self`, `constructor`, `__proto__`, `prototype`

---

## Event Types

Scripts are triggered by input events matched via dot-segment trigger patterns.

### Trigger Patterns

| Pattern | Matches |
|---------|---------|
| `ui.input.chat` | Chat text submissions |
| `ui.**` | All user interactions |
| `ap.create.note.**` | Incoming Note creation activities |
| `ap.**` | All incoming ActivityPub activities |

`*` matches a single segment, `**` matches one or more segments.

### Input Event Fields

All input events share:

```
id      : string  — Unique event ID
ts      : number  — Unix-ms timestamp
type    : string  — Event type discriminator
event   : string  — Dot-segment event name (used for trigger matching)
```

**UserInput** events add:

```
target  : APObject          — The object the user interacted with
text?   : string            — Free-text content (for text inputs)
inputKind : "gesture" | "natural" | "direct"
```

**ActivityStream** events add:

```
activity : Activity          — The inbound ActivityPub activity
ephemeral : boolean          — True for fire-and-forget (typing indicators)
raw      : string            — Original JSON string
```

---

## Examples

### Forward chat input as a Note

```js
// trigger: ui.input.chat
const content = event.text
if (content) {
  mint.createNote(content, { context: event.target.context })
}
```

### Display incoming activities

```js
// trigger: ap.**
display.showActivity(event.activity)
```

### Accept an invite on click

```js
// trigger: ui.**
const t = event.target
if (t.type === "Invite") {
  mint.accept(t, { context: t.context, audience: "private" })
}
```

### Route robot-page notes to LLM

```js
// trigger: ap.create.note.**
const obj = event.activity.object
const actor = event.activity.actor
if (obj.type === "Note" && obj.context && obj.context.includes("/robot")) {
  if (!actor.includes("+assistant")) {
    skill({ skillId: "chat", context: { content: obj.content } })
  }
}
```
