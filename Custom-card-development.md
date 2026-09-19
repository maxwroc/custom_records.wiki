The integration ships one Lovelace card
(`custom_components/custom_records/www/custom-records-card.js`), but the same
backend is exposed over the [WebSocket API](WebSocket-API-reference), so you can
build your own card or frontend on top of it.

## How the bundled card is built and served

- **No build step, no external dependencies** — it's a single plain-JS file
  (`custom-records-card.js`) defining a `CustomRecordsCard` custom element plus
  a `CustomRecordsCardEditor` visual editor (registered via
  `getConfigElement()`).
- **Serving** — `frontend.py` serves the file at
  `/custom_records/custom-records-card.js` via
  `hass.http.async_register_static_paths`, and injects it globally with
  `add_extra_js_url(...)` (with a `?v=<version>` cache-buster). That's why the
  card works as `type: custom:custom-records-card` without you adding a
  dashboard **Resource**.

To iterate on the bundled card, edit the JS file and reload the dashboard (a
hard refresh may be needed because HA's service worker caches custom cards
aggressively — the version query string handles this across releases).

## Talking to the backend

A card reads and writes data through WebSocket commands on the `hass`
connection, e.g.:

```js
// list records for a record type
const { records } = await hass.connection.sendMessagePromise({
  type: "custom_records/list_records",
  record_type: "blood_pressure",
  limit: 20,
});
records.forEach((record) => console.log(record.id, record.timestamp));

// add a record
await hass.connection.sendMessagePromise({
  type: "custom_records/add_record",
  record_type: "blood_pressure",
  fields: { systolic: 120, diastolic: 80, pulse: 65 },
});
```

Record IDs are strings. Image fields accept either a server-side source path
or an uploaded `file_id` when adding a record; returned image fields expose a
`media_source` URI. See the [image examples](WebSocket-API-reference#image-fields)
for browser upload, response handling, and resolving a displayable URL.

## Staying in sync

The integration fires a `custom_records_updated` event on the Home Assistant
event bus whenever a record type's data or definition changes — from **any**
source (this card, another tab, an automation's service call, the purge job,
etc.). Subscribe to it so an already-open card refetches instead of silently
going stale (the bundled card debounces bursts of these events before
refetching).

## Reference

See the [WebSocket API reference](WebSocket-API-reference) for the full list of
commands, their parameters, response shapes, and how to resolve `image` fields.
