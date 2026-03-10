# Mint API

Creates outbound ActivityPub activities. The AP engine fills `id`, `actor`, and `published` automatically.

Source: `packages/client-engine/src/services/activity-mint/api.ts`

---

## Create

### `mint.createNote(content, opts?)`

Create a Note (chat message, post, or reply).

| Param | Type | Description |
|-------|------|-------------|
| `content` | `string` | Text content of the note |
| `opts.context` | `string?` | Page URI this note belongs to |
| `opts.inReplyTo` | `string?` | URI of the object this is a reply to |
| `opts.audience` | `"public" \| "private"?` | Visibility (defaults to public) |
| `opts.ephemeral` | `boolean?` | Skip persistence |

```js
mint.createNote("Hello world", { context: pageUri })
mint.createNote("Great point!", { inReplyTo: noteUri, context: pageUri })
```

### `mint.createObject(object, opts?)`

Create an arbitrary AP object (Page, Article, etc.).

| Param | Type | Description |
|-------|------|-------------|
| `object` | `APObject` | The object to create |
| `opts` | `MintOptions?` | See [Common Types](index.md#mintoptions) |

```js
mint.createObject({
  id: "",
  type: "Page",
  name: "My Page",
  page: { type: "chat" }
}, { context: pageUri })
```

---

## Update / Delete

### `mint.update(object, opts?)`

Update an existing object. Pass the full updated object.

| Param | Type | Description |
|-------|------|-------------|
| `object` | `APObject` | The updated object (must include `id`) |
| `opts` | `MintOptions?` | See [Common Types](index.md#mintoptions) |

### `mint.delete(objectUri, opts?)`

Delete an object by URI.

| Param | Type | Description |
|-------|------|-------------|
| `objectUri` | `string` | URI of the object to delete |
| `opts` | `MintOptions?` | See [Common Types](index.md#mintoptions) |

---

## Social Verbs

### `mint.follow(targetUri, opts?)`

Follow an actor or page.

| Param | Type | Description |
|-------|------|-------------|
| `targetUri` | `string` | Actor or page URI to follow |

```js
mint.follow("https://remote.example/users/alice")
```

### `mint.like(objectUri, opts?)`

Like an object.

| Param | Type | Description |
|-------|------|-------------|
| `objectUri` | `string` | URI of the object to like |

### `mint.announce(objectUri, opts?)`

Announce (boost/share) an object.

| Param | Type | Description |
|-------|------|-------------|
| `objectUri` | `string` | URI of the object to boost |

### `mint.block(actorUri, opts?)`

Block an actor.

| Param | Type | Description |
|-------|------|-------------|
| `actorUri` | `string` | URI of the actor to block |

### `mint.flag(objectUri, opts?)`

Flag (report) an object or actor.

| Param | Type | Description |
|-------|------|-------------|
| `objectUri` | `string` | URI of the object/actor to report |

---

## Responses

### `mint.accept(object, opts?)`

Accept an activity (Follow request, Invite, etc.).

| Param | Type | Description |
|-------|------|-------------|
| `object` | `string \| APObject` | URI or object of the activity to accept |

```js
mint.accept(inviteUri, { context: pageUri, audience: "private" })
```

### `mint.reject(object, opts?)`

Reject an activity.

| Param | Type | Description |
|-------|------|-------------|
| `object` | `string \| APObject` | URI or object of the activity to reject |

### `mint.undo(object, opts?)`

Undo a previous activity (unfollow, unlike, etc.).

| Param | Type | Description |
|-------|------|-------------|
| `object` | `string \| APObject` | URI or object of the activity to undo |

---

## Invite

### `mint.invite(object, opts)`

Invite a user to a page.

| Param | Type | Description |
|-------|------|-------------|
| `object` | `PageInvitation` | Invitation object with `inviterName`, `inviteeName` |
| `opts.to` | `string[]` | **Required.** Actor URIs to invite |
| `opts.context` | `string` | Page URI being invited to |

```js
mint.invite(
  { id: "", type: "PageInvitation", inviterName: "bob", inviteeName: "alice" },
  { to: [actorUri], context: pageUri, audience: "private" }
)
```

---

## Collection Management

### `mint.add(object, opts?)`

Add an object to a collection.

| Param | Type | Description |
|-------|------|-------------|
| `object` | `string \| APObject` | URI or object to add |

### `mint.remove(object, opts?)`

Remove an object from a collection.

| Param | Type | Description |
|-------|------|-------------|
| `object` | `string \| APObject` | URI or object to remove |
