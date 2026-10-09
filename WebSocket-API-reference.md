The service and the bundled card both talk to the same backend, which is also
exposed over the WebSocket API for anyone building their own card or frontend.

Every request is a Home Assistant WebSocket message sent with
`hass.connection.sendMessagePromise(...)`; the promise resolves with the parsed
**response JSON** documented for each command (errors reject the promise). The
TypeScript snippets below highlight where that JSON arrives — look for the
`// ⤵ response JSON` marker.

Examples assume the card has Home Assistant's `hass` object. The client manages
the WebSocket message ID and unwraps the result envelope: do not call
`JSON.parse` or read `response.result`. Record IDs are opaque **strings**, not
numbers: new records use UUIDs, but CSV imports can preserve arbitrary text
IDs. Keep IDs exactly as returned; do not parse or normalize them. Example
record types and field keys must exist in your configuration.

## Contents

- [`custom_records/list_record_types`](#custom_recordslist_record_types)
- [`custom_records/list_records`](#custom_recordslist_records)
- [`custom_records/add_record`](#custom_recordsadd_record)
- [`custom_records/update_record`](#custom_recordsupdate_record)
- [`custom_records/delete_record`](#custom_recordsdelete_record)
- [`custom_records/validate_image_path`](#custom_recordsvalidate_image_path)
- [`custom_records/aggregate_records`](#custom_recordsaggregate_records)
- [`custom_records/get_field_stats`](#custom_recordsget_field_stats)
- [`custom_records/histogram_records`](#custom_recordshistogram_records)
- [`custom_records/compare_periods`](#custom_recordscompare_periods)
- [Image fields](#image-fields)

## Commands

### `custom_records/list_record_types`

Returns the configured record types and their field definitions, wrapped as
`{"record_types": [...]}`. Each record type has an `id` (its identifier, matched
against a card's configured `record_type`), a `name`, and `fields`. Each field
definition has a `key` (its identifier), `label` (display name), `type`,
`required`, `options` (for select types), and `default`.

**Request example**

```ts
interface FieldDefinition {
  key: string;
  label: string;
  type: string;
  required?: boolean;
  options?: string[];
  default?: unknown;
}

interface RecordTypeDef {
  id: string;
  name: string;
  fields: FieldDefinition[];
}

const response = await hass.connection.sendMessagePromise<{
  record_types: RecordTypeDef[];
}>({
  type: "custom_records/list_record_types",
});

// ⤵ response JSON — `response` is the parsed payload shown below
const bp = response.record_types.find((rt) => rt.id === "blood_pressure");
bp?.fields.forEach((f) => console.log(f.key, f.label, f.type));
```

**Response example**

```json
{
  "record_types": [
    {
      "id": "blood_pressure",
      "name": "Blood Pressure",
      "fields": [
        { "key": "systolic", "label": "Systolic", "type": "number", "required": true },
        { "key": "notes", "label": "Notes", "type": "text" }
      ]
    }
  ]
}
```

### `custom_records/list_records`

#### Non-paginated listing

Params:

- `record_type` (required)
- `start` / `end` — optional ISO datetimes
- `order` — optional: `desc` (default, newest first) or `asc` (oldest first).
  Orders by timestamp, then record ID in the same direction using binary text
  ordering. The order is independent of `limit` in both listing modes.
- `limit` — optional max rows, default **500**; larger values are capped at
  **500**. WebSocket listing never returns an unbounded result.
- `filter` — optional (see [Filtering](Dashboard-card#filtering))

Returns records wrapped as `{"records": [...]}`, where each record has the shape
`{"id": ..., "timestamp": ..., ...your fields}`.
Without opting into pagination, the response remains exactly this shape: no
`has_more` or `next_cursor` is added. The limit is not a total-history count,
and a non-paginated response does not establish that all matching records were
read.

**Request example**

```ts
interface MetricRecord {
  id: string;
  timestamp: string; // ISO 8601
  [field: string]: unknown; // your configured fields
}

const { records } = await hass.connection.sendMessagePromise<{
  records: MetricRecord[];
}>({
  type: "custom_records/list_records",
  record_type: "blood_pressure",
  order: "desc",
  limit: 20,
  // start: "2024-06-01T00:00:00Z",
  // end: "2024-06-30T23:59:59Z",
});

// ⤵ response JSON — `records` is the parsed array shown below
records.forEach((r) => console.log(r.timestamp, r.systolic));
```

**Response example**

```json
{
  "records": [
    { "id": "b4529947-faa9-46e7-b115-d2a60c55ef3c", "timestamp": "2024-06-01T00:00:00Z", "systolic": 120 }
  ]
}
```

#### Paginated listing

Add `paginate: true` to list more than 500 records in separate requests:

- `record_type`, `start`, `end`, `filter`, and `order` retain their normal
  meanings. Capture them once and resend the same scope on every page, including filter
  condition order. Changing `order` with an existing cursor produces
  `cursor_query_mismatch`; start a new traversal to change direction.
- `limit` is the optional page size: omitted means **500**, and larger values
  are capped at **500**, as with non-paginated listing. Use a size from
  **1 to 500**; it can change between pages without invalidating the cursor.
- `cursor` is omitted or `null` for the first page. For each subsequent page,
  send the previous response's `next_cursor` unchanged. It is opaque: never
  decode, construct, or persist it as a durable bookmark.
- A cursor cannot be used without `paginate: true`; even `cursor: null` without
  pagination is rejected with `invalid_cursor`.

```ts
interface RecordPage {
  records: MetricRecord[];
  has_more: boolean;
  next_cursor: string | null;
}

const scope = {
  record_type: "blood_pressure",
  order: "desc",
  end: new Date().toISOString(), // capture once, not again for each page
};

const first = await hass.connection.sendMessagePromise<RecordPage>({
  type: "custom_records/list_records",
  ...scope,
  paginate: true,
  limit: 20,
});
```

Only after the user requests another page, use the returned cursor:

```ts
if (first.has_more && first.next_cursor !== null) {
  const next = await hass.connection.sendMessagePromise<RecordPage>({
    type: "custom_records/list_records",
    ...scope,
    paginate: true,
    limit: 20,
    cursor: first.next_cursor,
  });
  console.log(next.records);
}
```

**Response example**

```json
{
  "records": [
    {"id": "imported-reading-A", "timestamp": "2024-06-01T00:00:00Z", "systolic": 120}
  ],
  "has_more": true,
  "next_cursor": "<opaque server-issued cursor>"
}
```

The final page has `has_more: false` and `next_cursor: null`; its `records`
can be nonempty or empty. Always use these fields rather than comparing the
page length with `limit`. `has_more` is equivalent to `next_cursor !== null`.
There is no total-count or offset field.

**Order and consistency**

Pages follow `order`: `desc` seeks strictly below the last returned
`(timestamp, id)` pair, while `asc` seeks strictly above it. Both timestamp and
ID use the selected direction, with binary text ordering for IDs. The server
preserves exact timestamp microseconds and arbitrary text IDs in its keyset;
clients must not rebuild boundaries with JavaScript millisecond timestamps,
subtract time, or locale-sort IDs.

Each page is a **live read, not a snapshot**. With `desc`, new records above
the last page's boundary are not inserted into subsequent pages; newly
backdated records below it can appear later. With `asc`, the reverse applies:
new records above the boundary can appear later if within the query's range,
while records inserted below it are not revisited. Start a new traversal to
see records inserted on the already-passed side of the boundary.
Deleted or retention-pruned records may disappear before they are fetched.
Deleting the boundary record does not invalidate the saved boundary.

Capturing an `end` bound limits the query's time range but does not freeze its
membership. Deduplicate appended records by exact ID and preserve server
order. Advance to the returned cursor even if deduplication removes overlap;
a non-advancing cursor is a protocol error, not a reason to loop.

**Retry and recovery**

Cursors are non-consuming: retry the same cursor and scope after a failed page
read. This retries a live query, not a cached response, so concurrent writes
can change its rows. Keep already displayed rows and the current cursor until
a page succeeds. Re-reading a page that ends at the same record returns the
same `next_cursor`.

The server keeps cursors in a bounded runtime cache with a **30-minute idle
expiry**, renewed when a matching cursor is successfully resolved, even if the
subsequent query fails. The cache holds at most **1,024 handles** and **4 MiB**
of accounted cursor state. Eviction, integration restart, or record-type/runtime
replacement can invalidate cursors sooner; they are not durable across reloads.

| Error | Meaning | Card behavior |
| --- | --- | --- |
| `invalid_cursor` | The cursor has an invalid type/format, or is supplied without pagination. | Show the error; do not treat it as the end of history. |
| `cursor_expired` | A well-formed handle is unknown, expired, evicted, or invalidated by a reload. | Keep loaded rows and offer an explicit **Restart history** action. |
| `cursor_query_mismatch` | The cursor does not belong to the requested query scope, including its `order`. | Fix the scope or explicitly start a new traversal; do not append a different query. |
| `pagination_resource_limit` | The exact cursor state cannot fit the cache's byte budget. | Show the resource error; do not truncate IDs, skip records, or claim completion. |

Do not automatically restart and merge a fresh first page into an old list.
See [custom-card pagination](Custom-card-development#loading-history-on-demand)
for an on-demand loading example. Use
[`aggregate_records`](#custom_recordsaggregate_records) or
[`get_field_stats`](#custom_recordsget_field_stats) for summaries and charts,
not a background loop that drains every raw history page.

### `custom_records/add_record`

Params: `record_type`, `fields`, optional `timestamp`. Same validation as the
`add_record` service. Returns the newly stored record wrapped as
`{"record": {...}}`.

Image fields accept a server-side source path or `{"file_id": "..."}` from a
browser upload; see [Image fields](#image-fields). The response contains the
image's `media_source` URI, not the input path or upload ID.

**Request example**

```ts
const { record } = await hass.connection.sendMessagePromise<{
  record: { id: string; timestamp: string; [field: string]: unknown };
}>({
  type: "custom_records/add_record",
  record_type: "blood_pressure",
  fields: { systolic: 120, diastolic: 80, pulse: 65 },
  timestamp: "2024-06-01T08:30:00Z", // optional; defaults to now
});

// ⤵ response JSON — `record` is the stored record shown below
console.log("stored id", record.id);
```

**Response example**

```json
{
  "record": {
    "id": "b4529947-faa9-46e7-b115-d2a60c55ef3c",
    "timestamp": "2024-06-01T08:30:00Z",
    "systolic": 120,
    "diastolic": 80,
    "pulse": 65
  }
}
```

### `custom_records/update_record`

Edits an existing record without changing its ID. This is a WebSocket command,
not a Home Assistant action.

Params:

- `record_type` (required) — the record type ID.
- `record_id` (required) — the exact string ID from a returned record.
- `fields` (required) — the **complete replacement field map**, not just the
  changes. Include every required field and every value you want to keep.
  Omitted optional fields reset to their configured default, or clear if there
  is no default. Use `null` to clear an optional field even if it has a default.
- `timestamp` — optional ISO datetime; omitted means **keep the existing
  timestamp**, not "now".

Returns `{"record": {...}}` with the full updated record, in the same format as
`add_record`. For example, updating the blood-pressure record above:

```ts
const { record } = await hass.connection.sendMessagePromise<{
  record: { id: string; timestamp: string; [field: string]: unknown };
}>({
  type: "custom_records/update_record",
  record_type: "blood_pressure",
  record_id: "b4529947-faa9-46e7-b115-d2a60c55ef3c",
  fields: { systolic: 125, diastolic: 80, pulse: 65 },
});

// Response JSON: same ID and timestamp, with systolic now 125.
console.log(record);
```

Errors include `not_found` (record missing), `unknown_record_type`,
`invalid_fields`, `invalid_datetime`, and `invalid_image`. Successful updates
fire the usual `custom_records_updated` event.

#### Updating images

For each image field, choose what to send:

| Goal | Field value |
| --- | --- |
| **Keep** the current image | Its unchanged `{"media_source": "..."}` object from a returned record. |
| **Replace** it | A new server-side source path or `{"file_id": "..."}` from a fresh browser upload. See [Image fields](#image-fields). |
| **Remove** it | `null` (optional image fields only). |

**Leaving an image field out does not keep its image**: the same omission
rules as other fields apply. A required image must be kept or replaced.
To keep an image, pass the whole object, not just its URI string, filename, or
resolved display URL. The reference must belong to the **same record and same
field**; you cannot copy an image from another record using its reference.

For example, if `existing` is a returned `doorbell_visits` record whose fields
are `photo` and `people_count`, this changes the count and keeps the photo:

```ts
await hass.connection.sendMessagePromise({
  type: "custom_records/update_record",
  record_type: "doorbell_visits",
  record_id: existing.id,
  fields: { people_count: 2, photo: existing.photo },
});
```

After a successful replacement or removal, the old managed image file is
deleted only if no record still uses it. A failed update leaves the stored
record and its images unchanged; a consumed upload may need uploading again
before retrying.

### `custom_records/delete_record`

Params: `record_type`, `record_id` (a string ID from a returned record).
Returns `{"deleted": true}` on success.

**Request example**

```ts
const { deleted } = await hass.connection.sendMessagePromise<{ deleted: boolean }>({
  type: "custom_records/delete_record",
  record_type: "blood_pressure",
  record_id: "b4529947-faa9-46e7-b115-d2a60c55ef3c",
});

// ⤵ response JSON — `deleted` is the parsed flag shown below
if (deleted) console.log("record removed");
```

**Response example**

```json
{ "deleted": true }
```

### `custom_records/validate_image_path`

Checks a source path on the Home Assistant server before adding an image.
Param: `path` (required string). This validates a server-side file, not a file
on the browser's device.

**Request example**

```ts
const result = await hass.connection.sendMessagePromise<{
  valid: boolean;
  error: string | null;
}>({
  type: "custom_records/validate_image_path",
  path: "/config/www/xray.jpg",
});

// Response JSON arrives here; invalid paths carry an error message.
if (result.valid) {
  console.log("Image path is valid");
} else {
  console.error(result.error);
}
```

**Response example**

```json
{ "valid": true, "error": null }
```

### `custom_records/aggregate_records`

Params:

- `record_type` (required)
- `op` — `sum`, `avg`, `min`, `max`, or `count` (single-metric request)
- `field` — a numeric field, required for `sum` / `avg` / `min` / `max`, not
  allowed for `count`
- `metrics` — instead of `op`/`field`, an array of up to **10** metric objects
  `{ "op": ..., "field": ..., "name": ... }` computed in one request. `name` is
  optional (defaults to `<op>_<field>`, or `count_count`) and must be unique.
  Cannot be combined with `op`/`field` or with `group_by`.
- `bucket` — the time axis. One of:
  - a calendar bucket: `hour`, `day`, `week`, or `month` (UTC boundaries; weeks
    start Monday)
  - a fixed-duration bucket such as `15m` or `2h` (minutes/hours only, aligned
    to the Unix epoch)
  - `auto` — picks a calendar bucket from the range (requires `start` and `end`):
    ≤2 days → `hour`, ≤90 days → `day`, ≤730 days → `week`, else `month`
  - omitted — one aggregate value for the whole matching range
- `group_by` — optional; group results by any field. `multi_select` fields
  expand into one group per selected value (a record can land in several groups;
  records with the field unset contribute to none). Cannot be combined with
  `metrics`.
- `cumulative` — optional bool; return running values across buckets (`sum` /
  `count` running totals, `avg` sample-weighted running average, `min` / `max`
  running extrema). Requires a `bucket`.
- `start` / `end` — optional ISO datetimes
- `filter` — optional (see [Filtering](Dashboard-card#filtering))
- `format` — optional: `table` (default) or `apexcharts`. `apexcharts` requires
  a `bucket` and/or `group_by`.

Results are sparse, ascending, and gap-omitted. The top-level key and row shape
depend on which params you combine (see the response examples).

**Request example**

```ts
interface AggregateBucketRow {
  start: string; // UTC ISO bucket start
  value: number | null;
  count: number;
}

const { buckets } = await hass.connection.sendMessagePromise<{
  buckets: AggregateBucketRow[];
}>({
  type: "custom_records/aggregate_records",
  record_type: "blood_pressure",
  op: "avg",
  field: "systolic",
  bucket: "day",
  start: "2024-06-01T00:00:00Z",
  end: "2024-06-30T23:59:59Z",
  format: "table",
});

// ⤵ response JSON — for this table + single-metric + bucket request it is `{ buckets }`
buckets.forEach((b) => console.log(b.start, b.value));
```

**Response examples**

`format: table`, single `op`/`field`, bucket only (the request above):

```json
{"buckets": [{"start": "2024-06-01T00:00:00+00:00", "value": 120, "count": 2}]}
```

With `group_by: "category"` as well as a bucket:

```json
{"buckets": [{"start": "2024-06-01T00:00:00+00:00", "group": "morning", "value": 120, "count": 2}]}
```

With `group_by` only (omit `bucket`):

```json
{"groups": [{"group": "morning", "value": 120, "count": 2}]}
```

Without either `bucket` or `group_by`:

```json
{"value": 120, "count": 2}
```

For multiple metrics, **replace** `op` and `field` with
`metrics: [{op: "avg", field: "systolic", name: "average"}, {op: "count"}]`.
With a bucket, the response is:

```json
{"buckets": [{"start": "2024-06-01T00:00:00+00:00", "values": {"average": 120, "count_count": 2}, "counts": {"average": 2, "count_count": 2}}]}
```

Without a bucket:

```json
{"values": {"average": 120, "count_count": 2}, "counts": {"average": 2, "count_count": 2}}
```

With `format: "apexcharts"` and a bucket, `x` is the UTC bucket start in
milliseconds since the Unix epoch. A single metric uses its field label as the
series name (`Count` for `count`); multiple metrics use their metric names, and
grouped requests produce one series per group:

```json
{"series": [{"name": "Systolic", "data": [{"x": 1717200000000, "y": 120}]}]}
```

With `format: "apexcharts"` and `group_by` only:

```json
{"labels": ["morning"], "series": [120]}
```

Changing these request options also changes the response type: use `groups`,
`values`/`counts`, or `series`/`labels` as shown rather than always destructuring
`buckets`.

### `custom_records/get_field_stats`

Returns summary statistics for a numeric field over an optional time range and
filter.

Params:

- `record_type` (required)
- `field` (required) — a numeric field
- `start` / `end` — optional ISO datetimes
- `filter` — optional (see [Filtering](Dashboard-card#filtering))
- `stats` — optional array selecting which statistics to return; omit for all.
  Supported: `first`, `last`, `min`, `max`, `sum`, `avg`, `count`.

`first` / `last` are the values on the chronologically earliest / latest
matching records (either may be `null` if that edge record has no value for the
field). `count` counts non-null values.

**Request example**

```ts
type FieldStat = "first" | "last" | "min" | "max" | "sum" | "avg" | "count";

const { stats } = await hass.connection.sendMessagePromise<{
  stats: Partial<Record<FieldStat, number | null>>;
}>({
  type: "custom_records/get_field_stats",
  record_type: "blood_pressure",
  field: "systolic",
  // stats: ["min", "max", "avg"], // omit for all
});

// ⤵ response JSON — `stats` is the parsed object shown below
console.log(`avg ${stats.avg} over ${stats.count} readings`);
```

**Response example**

```json
{
  "stats": {
    "first": 118, "last": 124,
    "min": 110, "max": 130, "sum": 4820, "avg": 120.5, "count": 40
  }
}
```

### `custom_records/histogram_records`

Builds a value-distribution histogram for a numeric field.

Params:

- `record_type` (required)
- `field` (required) — a numeric field
- `bin_count` — requested number of equal-width bins
- `bin_width` — fixed bin width (derives the bin count). Mutually exclusive with
  `bin_count`; when neither is given, **10** bins are used. Max **100** bins.
- `min` / `max` — optional explicit inclusive data bounds (values outside are
  excluded; a value exactly equal to `max` lands in the final bin)
- `start` / `end` — optional ISO datetimes
- `filter` — optional (see [Filtering](Dashboard-card#filtering))

Returns the bins plus the resolved bounds and width. A constant-value data set
yields a single bin.

**Request example**

```ts
interface HistogramBin {
  range_start: number;
  range_end: number;
  count: number;
}

const { bins, min, max, bin_width } = await hass.connection.sendMessagePromise<{
  bins: HistogramBin[];
  min: number | null;
  max: number | null;
  bin_width: number | null;
}>({
  type: "custom_records/histogram_records",
  record_type: "blood_pressure",
  field: "systolic",
  bin_count: 4,
  min: 110,
  max: 130,
});

// ⤵ response JSON — `bins` + resolved `min`/`max`/`bin_width`, shown below
bins.forEach((b) => console.log(`${b.range_start}-${b.range_end}: ${b.count}`));
```

**Response example**

```json
{
  "bins": [
    { "range_start": 110, "range_end": 115, "count": 4 },
    { "range_start": 115, "range_end": 120, "count": 11 },
    { "range_start": 120, "range_end": 125, "count": 9 },
    { "range_start": 125, "range_end": 130, "count": 6 }
  ],
  "min": 110,
  "max": 130,
  "bin_width": 5
}
```

### `custom_records/compare_periods`

Compares one aggregate between a current and a previous period.

Params:

- `record_type` (required)
- `op` — `sum`, `avg`, `min`, `max`, or `count`
- `field` — required for numeric ops, omitted for `count`
- `filter` — optional (see [Filtering](Dashboard-card#filtering))
- `group_by` — optional field to break the comparison down by group
- `current` (required) — `{ "start": <ISO>, "end": <ISO> }`
- `previous` — optional `{ "start": <ISO>, "end": <ISO> }`. When omitted, the
  immediately preceding equal-length period is used (adjacent, not overlapping).

`delta_pct` is `null` when the previous value is zero or unavailable. The
response shape depends on whether `group_by` is set (see the response examples).

**Request example**

```ts
const result = await hass.connection.sendMessagePromise<{
  current: { value: number | null; count: number };
  previous: { value: number | null; count: number };
  delta: number | null;
  delta_pct: number | null;
}>({
  type: "custom_records/compare_periods",
  record_type: "blood_pressure",
  op: "avg",
  field: "systolic",
  current: { start: "2024-06-01T00:00:00Z", end: "2024-06-30T23:59:59Z" },
});

// ⤵ response JSON — the ungrouped object shown below
console.log(result.delta_pct === null
  ? "Percentage change unavailable"
  : `${result.delta_pct.toFixed(1)}% vs previous period`);
```

**Response examples**

Ungrouped:

```json
{
  "current":  { "value": 120, "count": 20 },
  "previous": { "value": 100, "count": 18 },
  "delta": 20,
  "delta_pct": 20
}
```

Grouped (`group_by`) — every group appearing in either period is included;
groups missing from one period get a `null` value and a `count` of `0`:

```json
{
  "current":  [{ "group": "morning", "value": 120, "count": 20 }],
  "previous": [{ "group": "morning", "value": 100, "count": 18 }],
  "deltas":   [{ "group": "morning", "delta": 20, "delta_pct": 20 }]
}
```

With `group_by`, type `current` and `previous` as arrays of
`{group, value, count}`, and read changes from the `deltas` array rather than
the ungrouped `delta` and `delta_pct` properties.

## Image fields

**For new images** (`add_record` or `update_record`), an `image`-type field accepts
a source file path on the Home Assistant server or `{"file_id": "..."}` from a
browser upload.
The integration copies the image into its own managed storage. These are input
values, not the image objects returned by record APIs. To keep or remove an
existing image, see [Updating images](#updating-images).

### Adding an image from a server path

The source must be inside the Home Assistant config directory (typically
`/config`). A path on the browser's device will not work here.

**Request example**

```ts
const { record } = await hass.connection.sendMessagePromise<{
  record: { id: string; timestamp: string; scan: { media_source: string } };
}>({
  type: "custom_records/add_record",
  record_type: "xray",
  fields: { scan: "/config/www/xray-2024-06-01.jpg" },
  timestamp: "2024-06-01T08:30:00Z",
});

// Response JSON: the input path has become a media_source reference.
console.log(record.id, record.scan.media_source);
```

**Response example**

```json
{
  "record": {
    "id": "b4529947-faa9-46e7-b115-d2a60c55ef3c",
    "timestamp": "2024-06-01T08:30:00Z",
    "scan": {
      "media_source": "media-source://custom_records/xray/b4529947-faa9-46e7-b115-d2a60c55ef3c/scan"
    }
  }
}
```

### Adding an image from the browser

Use a file input with
`accept=".jpg,.jpeg,.png,.gif,.webp,.bmp"`. At form submission, upload the selected
`File` to Home Assistant's HTTP `/api/file_upload` endpoint, then pass the
returned `file_id` to `custom_records/add_record` or
`custom_records/update_record`. This is a two-step request:
the upload response is parsed with `.json()`, whereas the WebSocket response
is already parsed.

The bundled card limits each selected file to **10 MiB**; the example uses the
same limit. The server validates the filename extension, not the image contents.
An upload ID is temporary and consumed when processed: do not save it as an
image reference or reuse it for multiple records. If saving fails after the
upload has been consumed, upload the file again before retrying. Unknown or
expired upload IDs and rejected images can produce an `invalid_image` error.

**Request example**

Call this function with the selected `File` when the user submits the form.
Handle rejected promises in the card's submission handler and display the
error to the user.

```ts
async function addImageRecord(file: File) {
  if (!/\.(jpg|jpeg|png|gif|webp|bmp)$/i.test(file.name)) {
    throw new Error("Choose a supported image file");
  }
  if (file.size > 10 * 1024 * 1024) {
    throw new Error("Choose an image no larger than 10 MiB");
  }

  const body = new FormData();
  body.append("file", file);
  // HA supplies authentication; the browser sets the multipart boundary.
  const uploadResponse = await hass.fetchWithAuth("/api/file_upload", {
    method: "POST",
    body,
  });
  if (!uploadResponse.ok) {
    throw new Error(`Image upload failed (HTTP ${uploadResponse.status})`);
  }

  // HTTP response JSON arrives here.
  const upload: { file_id?: unknown } = await uploadResponse.json();
  if (typeof upload.file_id !== "string" || !upload.file_id) {
    throw new Error("Image upload response did not contain a file_id");
  }

  const { record } = await hass.connection.sendMessagePromise<{
    record: { id: string; timestamp: string; scan: { media_source: string } };
  }>({
    type: "custom_records/add_record",
    record_type: "xray",
    fields: { scan: { file_id: upload.file_id } },
  });

  // WebSocket response JSON: use media_source, not the temporary file_id.
  console.log(record.id, record.scan.media_source);
  return record;
}
```

**Response examples**

HTTP upload response:

```json
{ "file_id": "5411a3af88b64483a0ff347ef3f0a0ea" }
```

Subsequent `add_record` response (the same public shape as a server-path image):

```json
{
  "record": {
    "id": "b4529947-faa9-46e7-b115-d2a60c55ef3c",
    "timestamp": "2024-06-01T08:30:00Z",
    "scan": {
      "media_source": "media-source://custom_records/xray/b4529947-faa9-46e7-b115-d2a60c55ef3c/scan"
    }
  }
}
```

### Displaying a stored image

**On read** (`list_records` / `add_record` / `update_record` responses), a stored
image comes back as an object containing a `media_source` URI, not the file
bytes or its filename.
Use the returned URI rather than constructing it from the record ID yourself.

The URI is an identifier, not an HTTP image URL. Resolve it through Home
Assistant's `media_source/resolve_media` command when displaying the image.
The resolved URL is signed and short-lived; do not persist it as the image
reference. Resolve the URI again when a fresh URL is needed.

```ts
interface ImageFieldValue {
  media_source: string;
}

const { records } = await hass.connection.sendMessagePromise<{
  records: Array<{ id: string; scan?: ImageFieldValue | null }>;
}>({
  type: "custom_records/list_records",
  record_type: "xray",
});

const rec = records[0];
if (rec?.scan) {
  // Response JSON: scan contains the media_source identifier.
  const { url } = await hass.callWS<{ url: string }>({
    type: "media_source/resolve_media",
    media_content_id: rec.scan.media_source,
  });
  const image = document.createElement("img");
  image.src = hass.hassUrl(url);
  image.alt = "X-ray";
  // Append `image` to the card's DOM, or use its src in your render method.
}
```
