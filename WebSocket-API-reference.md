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

- `record_type`
- `op` — `sum`, `avg`, `min`, `max`, or `count`
- `bucket` — `day`, `week`, or `month` (bucketed by UTC calendar boundaries;
  weeks start Monday)
- `field` — a numeric field, required for `sum` / `avg` / `min` / `max`, not
  allowed for `count`
- `start` / `end` — optional ISO datetimes
- `filter` — optional (see [Filtering](Dashboard-card#filtering))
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
