The service and the bundled card both talk to the same backend, which is also
exposed over the WebSocket API for anyone building their own card or frontend.

Every request is a Home Assistant WebSocket message sent with
`hass.connection.sendMessagePromise(...)`; the promise resolves with the parsed
**response JSON** documented for each command (errors reject the promise). The
TypeScript snippets below highlight where that JSON arrives — look for the
`// ⤵ response JSON` marker.

## Contents

- [`custom_metrics/list_record_types`](#custom_metricslist_record_types)
- [`custom_metrics/list_records`](#custom_metricslist_records)
- [`custom_metrics/add_record`](#custom_metricsadd_record)
- [`custom_metrics/delete_record`](#custom_metricsdelete_record)
- [`custom_metrics/aggregate_records`](#custom_metricsaggregate_records)
- [`custom_metrics/get_field_stats`](#custom_metricsget_field_stats)
- [`custom_metrics/histogram_records`](#custom_metricshistogram_records)
- [`custom_metrics/compare_periods`](#custom_metricscompare_periods)
- [Image fields](#image-fields)

## Commands

### `custom_metrics/list_record_types`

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
  type: "custom_metrics/list_record_types",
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

### `custom_metrics/list_records`

Params:

- `record_type` (required)
- `start` / `end` — optional ISO datetimes
- `limit` — optional max rows, newest first (a server-side cap of **500**
  always applies even if you omit it or ask for more)
- `filter` — optional (see [Filtering](Dashboard-card#filtering))

Returns records wrapped as `{"records": [...]}`, where each record has the shape
`{"id": ..., "timestamp": ..., ...your fields}`.

**Request example**

```ts
interface MetricRecord {
  id: number;
  timestamp: string; // ISO 8601
  [field: string]: unknown; // your configured fields
}

const { records } = await hass.connection.sendMessagePromise<{
  records: MetricRecord[];
}>({
  type: "custom_metrics/list_records",
  record_type: "blood_pressure",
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
    { "id": 1, "timestamp": "2024-06-01T00:00:00Z", "systolic": 120 }
  ]
}
```

### `custom_metrics/add_record`

Params: `record_type`, `fields`, optional `timestamp`. Same validation as the
`add_record` service. Returns the newly stored record wrapped as
`{"record": {...}}`.

**Request example**

```ts
const { record } = await hass.connection.sendMessagePromise<{
  record: { id: number; timestamp: string; [field: string]: unknown };
}>({
  type: "custom_metrics/add_record",
  record_type: "blood_pressure",
  fields: { systolic: 120, diastolic: 80, pulse: 65 },
  // timestamp: "2024-06-01T08:30:00Z", // optional; defaults to now
});

// ⤵ response JSON — `record` is the stored record shown below
console.log("stored id", record.id);
```

**Response example**

```json
{
  "record": {
    "id": 42,
    "timestamp": "2024-06-01T08:30:00Z",
    "systolic": 120,
    "diastolic": 80,
    "pulse": 65
  }
}
```

### `custom_metrics/delete_record`

Params: `record_type`, `record_id`. Returns `{"deleted": true}` on success.

**Request example**

```ts
const { deleted } = await hass.connection.sendMessagePromise<{ deleted: boolean }>({
  type: "custom_metrics/delete_record",
  record_type: "blood_pressure",
  record_id: 42,
});

// ⤵ response JSON — `deleted` is the parsed flag shown below
if (deleted) console.log("record removed");
```

**Response example**

```json
{ "deleted": true }
```

### `custom_metrics/aggregate_records`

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
  type: "custom_metrics/aggregate_records",
  record_type: "blood_pressure",
  op: "avg",
  field: "systolic",
  bucket: "day",
  start: "2024-06-01T00:00:00Z",
  end: "2024-06-30T23:59:59Z",
  // format: "apexcharts",  // switches the response shape (see below)
  // group_by: "tag",       // adds a categorical axis → `group` on each row
  // cumulative: true,       // running values across buckets
  // metrics: [{ op: "avg", field: "systolic" }, { op: "max", field: "systolic" }],
});

// ⤵ response JSON — for this table + single-metric + bucket request it is `{ buckets }`
buckets.forEach((b) => console.log(b.start, b.value));
```

**Response examples**

`format: table` (single `op`/`field`):

```json
{"buckets": [{"start": "<UTC ISO>", "value": <number>, "count": <n>}]}                      // bucket only
{"buckets": [{"start": "<UTC ISO>", "group": <value>, "value": <number>, "count": <n>}]}    // bucket + group_by
{"groups":  [{"group": <value>, "value": <number>, "count": <n>}]}                          // group_by only
{"value": <number>, "count": <n>}                                                           // no bucket or group_by
```

`format: table` (multi-metric `metrics`):

```json
{"buckets": [{"start": "<UTC ISO>", "values": {"<name>": <number>}, "counts": {"<name>": <n>}}]}  // bucket
{"values": {"<name>": <number>}, "counts": {"<name>": <n>}}                                       // no bucket
```

`format: apexcharts`:

```json
{"series": [{"name": "<field label>", "data": [{"x": <epoch ms>, "y": <number>}]}]}   // bucket (one series per metric, or per group with group_by)
{"labels": [<group>, ...], "series": [<number>, ...]}                                 // group_by only (categorical, pie/bar friendly)
```

### `custom_metrics/get_field_stats`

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
  type: "custom_metrics/get_field_stats",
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

### `custom_metrics/histogram_records`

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
  type: "custom_metrics/histogram_records",
  record_type: "blood_pressure",
  field: "systolic",
  bin_count: 4,
  // bin_width: 5, // mutually exclusive with bin_count
  // min: 110, max: 130,
});

// ⤵ response JSON — `bins` + resolved `min`/`max`/`bin_width`, shown below
bins.forEach((b) => console.log(`${b.range_start}-${b.range_end}: ${b.count}`));
```

**Response example**

```json
{
  "bins": [
    { "range_start": 110, "range_end": 115, "count": 4 },
    { "range_start": 115, "range_end": 120, "count": 11 }
  ],
  "min": 110,
  "max": 130,
  "bin_width": 5
}
```

### `custom_metrics/compare_periods`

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
  type: "custom_metrics/compare_periods",
  record_type: "blood_pressure",
  op: "avg",
  field: "systolic",
  current: { start: "2024-06-01T00:00:00Z", end: "2024-06-30T23:59:59Z" },
  // previous: { start: "...", end: "..." }, // omit to auto-derive the preceding period
  // group_by: "tag", // switches to the grouped shape (see below)
});

// ⤵ response JSON — the ungrouped object shown below
console.log(`${result.delta_pct?.toFixed(1)}% vs previous period`);
```

**Response examples**

Ungrouped:

```json
{
  "current":  { "value": <number>, "count": <n> },
  "previous": { "value": <number>, "count": <n> },
  "delta": <number>,
  "delta_pct": <number>
}
```

Grouped (`group_by`) — every group appearing in either period is included;
groups missing from one period get a `null` value and a `count` of `0`:

```json
{
  "current":  [{ "group": <value>, "value": <number>, "count": <n> }],
  "previous": [{ "group": <value>, "value": <number>, "count": <n> }],
  "deltas":   [{ "group": <value>, "delta": <number>, "delta_pct": <number> }]
}
```

## Image fields

**On write** (`add_record`), an `image`-type field takes a **source file path**
inside an allow-listed root (the HA config dir, i.e. `/config`). The integration
copies that file into its own managed storage:

```ts
await hass.connection.sendMessagePromise({
  type: "custom_metrics/add_record",
  record_type: "xray",
  fields: { scan: "/config/www/xray-2024-06-01.jpg" },
});
```

**On read** (`list_records` / `add_record` responses), the same field comes back
as a small object holding a ready-to-use, deterministic `media_source` link —
never the raw file, and no longer a `{"f": ...}` filename object:

```json
{ "media_source": "media-source://custom_metrics/<record_type>/<record_id>/<field_key>" }
```

The link is generated at response time from the record/field identifiers, so it
always stays in sync. It is **unsigned**, so resolve it through the core
`media_source/resolve_media` command to get a signed URL you can put in an
`<img>` tag:

```ts
interface ImageFieldValue {
  media_source: string; // media-source://custom_metrics/...
}

const { records } = await hass.connection.sendMessagePromise<{
  records: Array<{ id: number; scan?: ImageFieldValue }>;
}>({
  type: "custom_metrics/list_records",
  record_type: "xray",
});

const rec = records[0];
if (rec.scan) {
  // ⤵ the field value is `{ media_source: "..." }` — resolve it to a real URL
  const { url } = await hass.callWS<{ url: string }>({
    type: "media_source/resolve_media",
    media_content_id: rec.scan.media_source,
  });
  // <img src={url} /> — signed and short-lived
}
```
