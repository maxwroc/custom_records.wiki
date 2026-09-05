The service and the bundled card both talk to the same backend, which is also
exposed over the WebSocket API for anyone building their own card or frontend.

## Commands

### `custom_metrics/list_record_types`

Returns the configured record types and their field definitions, wrapped as
`{"record_types": [...]}`. Each record type has an `id` (its identifier, matched
against a card's configured `record_type`), a `name`, and `fields`. Each field
definition has a `key` (its identifier), `label` (display name), `type`,
`required`, `options` (for select types), and `default`.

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
`{"id": ..., "timestamp": ..., ...your fields}`:

```json
{
  "records": [
    { "id": 1, "timestamp": "2024-06-01T00:00:00Z", "systolic": 120 }
  ]
}
```

### `custom_metrics/add_record`

Params: `record_type`, `fields`, optional `timestamp`. Same validation as the
`add_record` service.

### `custom_metrics/delete_record`

Params: `record_type`, `record_id`.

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

Results are sparse, ascending, and gap-omitted. The exact shape depends on which
params you combine.

**`format: table` (single `op`/`field`):**

```json
{"buckets": [{"start": "<UTC ISO>", "value": <number>, "count": <n>}]}                      // bucket only
{"buckets": [{"start": "<UTC ISO>", "group": <value>, "value": <number>, "count": <n>}]}    // bucket + group_by
{"groups":  [{"group": <value>, "value": <number>, "count": <n>}]}                          // group_by only
{"value": <number>, "count": <n>}                                                           // no bucket or group_by
```

**`format: table` (multi-metric `metrics`):**

```json
{"buckets": [{"start": "<UTC ISO>", "values": {"<name>": <number>}, "counts": {"<name>": <n>}}]}  // bucket
{"values": {"<name>": <number>}, "counts": {"<name>": <n>}}                                       // no bucket
```

**`format: apexcharts`:**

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

`delta_pct` is `null` when the previous value is zero or unavailable.

**Ungrouped:**

```json
{
  "current":  { "value": <number>, "count": <n> },
  "previous": { "value": <number>, "count": <n> },
  "delta": <number>,
  "delta_pct": <number>
}
```

**Grouped (`group_by`)** — every group appearing in either period is included;
groups missing from one period get a `null` value and a `count` of `0`:

```json
{
  "current":  [{ "group": <value>, "value": <number>, "count": <n> }],
  "previous": [{ "group": <value>, "value": <number>, "count": <n> }],
  "deltas":   [{ "group": <value>, "delta": <number>, "delta_pct": <number> }]
}
```

## Image fields

An `image`-type field's value in `list_records` / `add_record` responses is a
small object (e.g. `{"f": "<generated-filename>"}`), not the raw file. To
resolve it to something displayable, browse:

```
media-source://custom_metrics/<record_type>/<record_id>/<field_key>
```
