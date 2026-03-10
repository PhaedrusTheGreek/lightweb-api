# Display API

Pushes content to the user's screen via WebSocket. Each function emits a `DisplayEvent` into the pipeline.

Source: `packages/client-engine/src/services/display/api.ts`

---

### `display.showActivity(activity)`

Render an activity bubble (chat message, post, notification, etc.).

| Param | Type | Description |
|-------|------|-------------|
| `activity` | `DenormalizedActivity` | The activity to display |

```js
display.showActivity(event.activity)
```

### `display.showPage(page)`

Load a full page into the viewport.

| Param | Type | Description |
|-------|------|-------------|
| `page` | `LwPage` | Complete page object with metadata and items |

### `display.clear()`

Clear the current page view.

```js
display.clear()
```

### `display.navigate(pageUri)`

Navigate to a local page by URI.

| Param | Type | Description |
|-------|------|-------------|
| `pageUri` | `string` | Local page URI to navigate to |

```js
display.navigate("https://example.com/users/bob/page/inbox")
```

### `display.navigateRemote(uri)`

Navigate to a remote actor or page by URI or @handle.

| Param | Type | Description |
|-------|------|-------------|
| `uri` | `string` | Remote actor URI or @handle |

```js
display.navigateRemote("@alice@remote.example")
```
