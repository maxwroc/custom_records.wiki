# WebSocket API reference

The service and the bundled card both talk to the same backend, which is also
exposed over the WebSocket API for anyone building their own card or frontend.

## Commands

### `custom_metrics/list_record_types`

Returns the configured record types and their field definitions.

### `custom_metrics/list_records`

Params:

- `record_type` (required)
- `start` / `end` — optional ISO datetimes
- `limit` — optional max rows, newest first (a server-side cap of **500**
  always applies even if you omit it or ask for more)
- `filter` — optional (see [Filtering](Dashboard-Card#filtering))

Returns records as `{"id": ..., "timestamp": ..., ...your fields}`.

### `custom_metrics/add_record`

Params: `record_type`, `fields`, optional `timestamp`. Same validation as the
`add_record` service.

### `custom_metrics/delete_record`

Params: `record_type`, `record_id`.

### `custom_metrics/aggregate_records`

Params:

- `record_type`
- `op` — `sum`, `avg`, `min`, `max`, or `count`
- `bucket` — `day`, `week`, or `month` (bucketed by UTC calendar boundaries;
  weeks start Monday)
- `field` — a numeric field, required for `sum` / `avg` / `min` / `max`, not
  allowed for `count`
- `start` / `end` — optional ISO datetimes
- `filter` — optional (see [Filtering](Dashboard-Card#filtering))
- `format` — optional: `table` (default) or `apexcharts`

Returns sparse, ascending, gap-omitted buckets:

```json
{"buckets": [{"start": "<UTC ISO>", "value": <number>, "count": <values aggregated>}]}
```

or, with `format: apexcharts`, a series ready to feed an ApexCharts-based card:

```json
{"series": [{"name": "...", "data": [{"x": <epoch ms>, "y": <number>}]}]}
```

## Image fields

An `image`-type field's value in `list_records` / `add_record` responses is a
small object (e.g. `{"f": "<generated-filename>"}`), not the raw file. To
resolve it to something displayable, browse:

```
media-source://custom_metrics/<record_type>/<record_id>/<field_key>
```
