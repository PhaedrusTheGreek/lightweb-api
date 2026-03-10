# Lightweb Configuration Guide

Welcome to Lightweb! This guide will teach you how to set up rules that control your social experience — what you see, who can talk to you, and how your pages behave. Think of it like programming a smart home, but for your social space on the internet.

## How Lightweb Works (The Short Version)

Lightweb is a social platform where everything that happens is an **event**. When someone sends you a message — that's an event. When you tap a button — that's an event. When someone tries to follow you — event.

Your **Rule Engine** is like a little robot that watches all these events. You tell it: "When *this* happens, do *that*." That's it. That's the whole system.

```
Something happens  -->  Your rules check it  -->  Your rules react
   (event)              (trigger match)           (action)
```

There are three things your rules can do:

| Action | What it does |
|--------|-------------|
| `mint.*` | Send social actions (post, follow, block, like, etc.) |
| `display.*` | Change what you see on screen |
| `skill()` | Ask the AI assistant for help with something complex |

## Your First Rule

A rule has three parts:

1. **Trigger** — which events to listen for
2. **Script** — what to do when the event fires
3. **Description** — a note to your future self about what this rule does

Here's the simplest rule possible — it shows you every incoming message:

```js
// trigger: ap.**
display.showActivity(event.activity)
```

That's one line. `ap.**` means "any activity from the network" and `display.showActivity` puts it on your screen.

## Triggers — Choosing What to Listen For

Triggers use dot-separated patterns with wildcards:

| Pattern | What it catches |
|---------|----------------|
| `ap.**` | Everything from the network (messages, follows, likes, all of it) |
| `ap.create.note.**` | New messages/posts |
| `ap.follow.**` | Follow requests |
| `ui.input.chat` | When you type and send a chat message |
| `ui.**` | Any button tap, gesture, or input from you |

`*` matches one segment. `**` matches one or more. So `ap.create.*.**` catches any type of Create activity, while `ap.create.note.in` only catches inbound notes.

## The `event` Object — What Just Happened?

Every script gets an `event` object. Its shape depends on the trigger:

**For incoming network activities** (`ap.**`):
```js
event.activity         // the full activity
event.activity.actor   // who did it (their URI)
event.activity.object  // the thing they acted on
event.activity.type    // "Create", "Follow", "Like", etc.
event.ephemeral        // true for typing indicators and presence
```

**For your own UI actions** (`ui.**`):
```js
event.payload.target   // the object you tapped/interacted with
event.context          // the page you're currently on
```

**For chat input** (`ui.input.chat`):
```js
event.payload.target.content  // the text you typed
event.context                 // the page you're chatting on
```

## Actions — Making Things Happen

### Sending Social Actions (`mint.*`)

The mint API creates outbound activities. The platform fills in your identity and timestamps automatically.

**Post a message:**
```js
mint.createNote("Hello everyone!", { context: pageUri })
```

**Reply to something:**
```js
mint.createNote("Great point!", {
  inReplyTo: event.activity.object.id,
  context: event.activity.object.context
})
```

**Follow someone:**
```js
mint.follow("https://other-server.example/users/alice")
```

**Block someone:**
```js
mint.block("https://other-server.example/users/spammer")
```

**Like a post:**
```js
mint.like(event.activity.object.id)
```

**Accept a follow request or invite:**
```js
mint.accept(event.activity, { audience: "private" })
```

**Undo something you did (unfollow, unlike, etc.):**
```js
mint.undo(event.activity)
```

**Report something inappropriate:**
```js
mint.flag(event.activity.object.id)
```

Every mint function takes an optional second argument with these options:

```
context?    page URI this belongs to
to?         who to send it to (actor URIs)
cc?         secondary audience
audience?   "public" or "private"
ephemeral?  true = don't save it permanently
```

### Controlling Your Screen (`display.*`)

```js
display.showActivity(activity)     // show a message/post
display.showPage(page)             // load a whole page
display.clear()                    // clear the screen
display.navigate(pageUri)          // go to one of your pages
display.navigateRemote(uri)        // visit someone else's page
```

### Asking the AI for Help (`skill()`)

```js
skill({ skillId: "chat", context: { content: "Summarize my inbox" } })
```

This hands off to the AI assistant, which can use tools, have a conversation, and take actions on your behalf.

---

## Real-Life Examples

### Auto-Reply When You're Away

```js
// trigger: ap.create.note.**
const note = event.activity.object
if (note.context && note.context.includes("/inbox")) {
  mint.createNote("Hey! I'm away right now, I'll get back to you soon.", {
    inReplyTo: note.id,
    context: note.context
  })
}
```

### Welcome New Followers

```js
// trigger: ap.follow.in
const who = event.activity.actor
mint.createNote("Thanks for following me! Welcome!", {
  to: [who]
})
```

### Auto-Accept Invites from Friends

```js
// trigger: ap.**
const friends = [
  "https://server.example/users/alice",
  "https://server.example/users/bob"
]
if (event.activity.type === "Invite") {
  const from = event.activity.actor
  if (friends.some((f) => from === f)) {
    mint.accept(event.activity, { audience: "private" })
  }
}
```

### Send Notes to the AI on Your Robot Page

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

The `!actor.includes("+assistant")` check prevents the AI from replying to its own messages (infinite loop!).

---

## Staying Safe — Rules for Protection

This is the most important section. Lightweb gives you real control over your online experience. Here are rules you can set up to keep yourself safe.

### Block Messages with Bad Words

```js
// trigger: ap.create.note.**
const badWords = ["badword1", "badword2", "badword3"]
const content = event.activity.object.content
if (content) {
  const lower = content.toLowerCase()
  if (badWords.some((w) => lower.includes(w))) {
    mint.flag(event.activity.object.id)
  }
}
```

This catches incoming messages containing words you don't want to see, and automatically reports them. The message never shows on your screen because you didn't call `display.showActivity` — you only flagged it.

### Only Show Messages from People You Know

```js
// trigger: ap.create.note.**
const myFriends = [
  "https://server.example/users/mom",
  "https://server.example/users/dad",
  "https://server.example/users/best-friend"
]
const sender = event.activity.actor
if (myFriends.some((f) => sender === f)) {
  display.showActivity(event.activity)
}
```

This is a **allowlist**. Instead of trying to block bad people (there are too many), you only let in the good ones. Messages from anyone not on your list simply don't appear. They're not deleted — they just never reach your screen.

**Tip:** This is way more powerful than blocking. You don't need to know who the bad actors are. You only need to know who your friends are.

### Auto-Block Strangers Who Message You Directly

```js
// trigger: ap.create.note.**
const trusted = [
  "https://server.example/users/mom",
  "https://server.example/users/dad"
]
const sender = event.activity.actor
const obj = event.activity.object
if (obj.context && obj.context.includes("/inbox")) {
  if (!trusted.some((t) => sender === t)) {
    mint.block(sender)
    mint.flag(obj.id)
  }
}
```

If someone you don't know sends a message to your inbox directly, this rule blocks them *and* reports the message automatically. Your parents can review the reports later.

### Hide Ephemeral / Typing Indicators

```js
// trigger: ap.**
if (!event.ephemeral) {
  display.showActivity(event.activity)
}
```

Ephemeral activities (typing indicators, read receipts, presence status) can be used to track when you're online. This rule filters them out silently.

### No Public Posts — Private Only

```js
// trigger: ui.input.chat
const content = event.payload && event.payload.target && event.payload.target.content
if (content) {
  mint.createNote(content, {
    context: event.context,
    audience: "private"
  })
}
```

This replaces the default chat-to-note rule. Every message you send is private by default — only the people in the conversation can see it. Nothing you post goes to the wider network.

### Ask the AI to Check Messages Before Showing Them

```js
// trigger: ap.create.note.**
const obj = event.activity.object
if (obj.content) {
  skill({
    skillId: "chat",
    context: {
      content: `A message just arrived. Please check if this is safe and appropriate for me to read. If it is, show it to me using display.showActivity. If not, flag it. Here is the message: "${obj.content}"`
    }
  })
}
```

This is the nuclear option for safety. Every incoming message goes through your AI assistant first. The assistant reads it, decides if it's appropriate, and either shows it to you or flags it. This adds a small delay but gives you an AI-powered content filter.

### Block Follow Requests from Unknown Servers

```js
// trigger: ap.follow.in
const trustedServers = [
  "school.example",
  "family-server.example"
]
const actor = event.activity.actor
const isTrusted = trustedServers.some((s) => actor.includes(s))
if (isTrusted) {
  mint.accept(event.activity, { audience: "private" })
} else {
  mint.reject(event.activity)
}
```

Federated networks mean anyone from any server can try to follow you. This rule only accepts follows from servers you trust (your school, your family's server, etc.) and automatically rejects everything else.

### Quiet Hours — Silence After Bedtime

```js
// trigger: ap.**
const hour = new Date(event.ts).getHours()
if (hour >= 8 && hour < 21) {
  display.showActivity(event.activity)
}
```

Messages that arrive between 9 PM and 8 AM just don't show up. They're still saved in your inbox — you'll see them when rules process them during allowed hours. (Note: you'd replace the default `display-incoming-content` built-in rule with this one.)

---

## Voice Commands — Talking to Your Assistant

You don't have to write rules by hand. Your AI assistant can create them for you. Just talk to it (or type) naturally:

> "Only show me messages from Mom and Dad"

The assistant understands what you want and creates the allowlist rule for you.

> "Block anyone who isn't from my school's server"

The assistant creates a server-level block rule.

> "If someone sends me a weird message, report it and don't show it to me"

The assistant creates a content-screening rule with `mint.flag()`.

> "Remind me to check my messages every day at 4 PM"

The assistant creates a scheduled rule.

> "I don't want anyone to see when I'm typing"

The assistant adjusts your ephemeral activity settings.

The assistant uses the same `mint.*`, `display.*`, and `skill()` APIs that rules use. It can create rules, modify them, delete them, and test them — all from a conversation.

### How Voice Works

When you talk to Lightweb (through a voice interface or by typing), your words become a `ui.input.chat` event. A built-in rule sends that to the AI assistant via `skill()`. The assistant interprets what you said and either:

1. Takes an immediate action (follows someone, blocks someone, posts a note)
2. Creates a new rule for ongoing behavior ("always block messages from...")
3. Answers a question ("who followed me today?")

The key insight: the AI assistant has access to the same API you'd use in a rule script. There's no separate "admin panel" — everything is controlled through conversation and rules.

---

## Putting It All Together — A Safe Setup

Here's what a complete safety configuration might look like for a young user:

| Rule | Trigger | What it does |
|------|---------|-------------|
| Friends-only inbox | `ap.create.note.**` | Only show messages from approved contacts |
| Auto-reject strangers | `ap.follow.in` | Only accept follows from trusted servers |
| Content filter | `ap.create.note.**` | AI screens messages before displaying |
| Private-by-default | `ui.input.chat` | All outgoing messages are private |
| Quiet hours | `ap.**` | No notifications between 9 PM and 8 AM |
| Auto-report bad words | `ap.create.note.**` | Flag messages with inappropriate language |
| No typing indicators | `ap.**` | Filter out ephemeral tracking activities |

Each of these is a small, independent rule. They stack on top of each other — a message has to pass through *all* matching rules. If any rule doesn't call `display.showActivity`, the message doesn't appear.

## Rule Priority

Rules run in priority order (lowest number = runs first). Built-in system rules use priorities 5-10. Set your safety rules to priority 1-4 so they run *before* anything else:

```
priority: 1   →  Content filter (AI screening)
priority: 2   →  Friends-only allowlist
priority: 3   →  Quiet hours
priority: 10  →  Display incoming content (built-in, only reached if allowed)
```

If a high-priority rule doesn't display the message, lower-priority rules still run but the message was already filtered. To fully prevent display, your filtering rule should *not* call `display.showActivity` — just skip it or flag it.

---

## Language Quick Reference

Scripts use a safe subset of JavaScript. Here's what you can use:

**Allowed:** variables (`const`, `let`), `if`/`else`, arrow functions (`=>`), template strings, object/array literals, spread (`...`), comparison operators, math, `typeof`, `in`

**Not allowed:** loops (`for`, `while`), `class`, `async/await`, `import`, `try/catch`, `new`, regular function declarations

**Available methods:**
- Arrays: `map`, `filter`, `find`, `some`, `every`, `includes`, `reduce`, `flat`, `concat`, `slice`, `join`, `forEach`
- Strings: `toLowerCase`, `toUpperCase`, `trim`, `split`, `startsWith`, `endsWith`, `includes`, `replace`, `replaceAll`, `slice`, `substring`, `match`
- Objects: `Object.keys`, `Object.values`, `Object.entries`, `Object.assign`
- JSON: `JSON.parse`, `JSON.stringify`
- Math: `Math.min`, `Math.max`, `Math.floor`, `Math.ceil`, `Math.round`, `Math.abs`

**Limits:** 10,000 computation steps and 50 API calls per script execution.

For the full language spec, see the [Scripting Language Reference](scripting.md). For all available mint and display functions, see the [Mint API](mint.md) and [Display API](display.md) references.
