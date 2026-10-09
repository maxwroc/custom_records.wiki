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
  order: "desc",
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

Record IDs are opaque strings, including arbitrary text IDs from CSV imports;
preserve them exactly rather than assuming every ID is a UUID.
Image fields accept a server-side source path or an uploaded `file_id` when
adding or replacing an image; returned image fields expose a `media_source`
URI. See the [image examples](WebSocket-API-reference#image-fields)
for browser upload, response handling, and resolving a displayable URL.

To edit a record, use
[`custom_records/update_record`](WebSocket-API-reference#custom_recordsupdate_record)
with its exact ID and the complete field map, not just changed values. Pass
back each existing image's `media_source` object to keep it; omitting an image
does not preserve it. See [Updating images](WebSocket-API-reference#updating-images).

## Staying in sync

The integration fires a `custom_records_updated` event on the Home Assistant
event bus whenever a record type's data or definition changes — from **any**
source (this card, another tab, an automation's service call, the purge job,
etc.). Subscribe to it so live card views stay up to date (the bundled card
debounces bursts of these events before refetching). Clean up subscriptions
when the card disconnects.

For a custom card with an **on-demand history view**, keep its loaded list
separate from live summaries, charts, and schema validation. An update event
should not reset, refetch, or insert new records into that open list. Append
older pages only when the user requests them; reopening starts fresh. Remove a
successfully deleted displayed record locally by its exact ID without resetting
the cursor. Already displayed rows otherwise remain unchanged.

## Loading history on demand

Call [`custom_records/list_records`](WebSocket-API-reference#paginated-listing)
directly with `paginate: true`. Each request defaults to at most 500 records;
set `limit` to choose a smaller batch. `order` accepts `asc` or `desc` and
defaults to `desc` independently of the batch size.

For newest-first history such as Tankrupt's, the example explicitly captures
`order: "desc"` with the query scope. Keep it unchanged across pages.
Create one loader per history opening; call `loadMore()` for the initial page
and then once per **Load more** activation, never in a background drain loop:

```ts
interface HistoryRecord {
  id: string;
  timestamp: string;
  [field: string]: unknown;
}

interface HistoryPage {
  records: HistoryRecord[];
  has_more: boolean;
  next_cursor: string | null;
}

function createHistoryLoader(recordType: string) {
  const scope = {
    record_type: recordType,
    order: "desc",
    end: new Date().toISOString(),
    // Capture any start/filter here too; never recompute them per page.
  };
  const records: HistoryRecord[] = [];
  const seen = new Set<string>();
  let cursor: string | null = null;
  let hasMore = true;
  let pending = false;
  let closed = false;

  return {
    records,
    get hasMore() { return hasMore; },
    get pending() { return pending; },
    close() { closed = true; },
    async loadMore(limit = 20) {
      if (closed || pending || !hasMore) return;
      pending = true;
      try {
        const page = await hass.connection.sendMessagePromise<HistoryPage>({
          type: "custom_records/list_records",
          ...scope,
          paginate: true,
          limit,
          ...(cursor === null ? {} : { cursor }),
        });
        if (closed) return;
        if (
          !Array.isArray(page.records) ||
          typeof page.has_more !== "boolean" ||
          !(page.next_cursor === null ||
            (typeof page.next_cursor === "string" && page.next_cursor.length > 0)) ||
          page.has_more !== (page.next_cursor !== null) ||
          (page.has_more && page.next_cursor === cursor) ||
          page.records.some((record) => typeof record.id !== "string")
        ) {
          throw new Error("Invalid or non-advancing history page");
        }
        for (const record of page.records) {
          if (!seen.has(record.id)) {
            seen.add(record.id);
            records.push(record);
          }
        }
        cursor = page.next_cursor;
        hasMore = page.has_more;
      } finally {
        pending = false;
      }
    },
  };
}
```

The caller must catch rejected `loadMore()` promises and display the error,
including transport, authentication, setup, and malformed-response failures.
Do not silently fall back to non-paginated listing.
Disable **Load more** while `pending`; on failure, preserve rows, cursor, and
scroll and offer **Retry** for the same read. Report "`N` loaded", not an
immutable total. Close the loader when the view closes or its configuration or
filters change so late responses cannot populate a different view. If a card
allows changing `order`, that also requires a new loader, not reuse of its
cursor.

For `cursor_expired`, keep the list visible and offer **Restart history** as
explicit error recovery: close the old loader and create a new one. Do not add
an ordinary Refresh button or silently restart on update events/reconnection.
Treat `invalid_cursor` and `cursor_query_mismatch` as errors, never as an empty
successful page. See the
[API's cursor contract](WebSocket-API-reference#paginated-listing) for scope,
expiry, and live-read semantics.

This preserves the **displayed list**, not a database snapshot: with this
descending loader, backfilled records below the cursor can appear later, and
records deleted before fetching will be absent. Do not sort appended rows
locally or construct cursors from dates/IDs. Summary and chart requests should
continue using server aggregates,
independently of how many history pages the user has loaded.

## Reference

See the [WebSocket API reference](WebSocket-API-reference) for the full list of
commands, their parameters, response shapes, and how to resolve `image` fields.
