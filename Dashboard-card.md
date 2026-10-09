Add a card to any dashboard with:

```yaml
type: custom:custom-records-card
record_type: blood_pressure
title: Blood Pressure
```

The card lists existing records for that record type and includes an **Add
record** button that opens a popup form to add new ones. Required fields are
marked with `*`, configured defaults are pre-filled, and Enter submits the
form. It's auto-registered by the integration, so you never need to add
anything under Settings → Dashboards → Resources.

## All card config options

| Option | Default | Description |
| --- | --- | --- |
| `record_type` | *(required)* | The record type id to show/add records for. |
| `title` | the record type's name | Card header text. |
| `last` | `20` | How many records to show, or how far back. Either a positive integer count (`last: 20`) or a duration — `30m`, `12h`, `3d`, `2w` (minutes/hours/days/weeks) — meaning "everything from that far back". Either way, at most 500 records are ever fetched. |
| `filter` | *(none)* | Only show/count records matching every condition — see [Filtering](#filtering) below. |
| `columns` | *(none, all fields)* | Only show these table columns, in this order — see [Choosing which columns to show](#choosing-which-columns-to-show) below. |
| `show_add_record` | `true` | Show the "Add record" button (which opens the add-record popup). |
| `show_actions` | `true` | Show a per-row actions menu (⋮) with [Edit](Adding-a-record#editing-a-record) and Delete. Delete asks for confirmation before removing the record. |
| `image_header_field` | `timestamp` | Image preview dialog title: the formatted record timestamp, or a non-image field key shown as `Label: value`. |
| `image_overlay_fields` | `[]` | Ordered list of `{field, label?}` objects for non-image fields to display over the preview. Labels default to the configured field labels. |

## Images

In the **Add record** dialog, image fields default to uploading a file from your
browser. Use the mode-switch icon in the image control to enter a file path on
the Home Assistant server instead. The control shows a preview thumbnail and
lets you clear the selected image.
Browser uploads support `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, and `.bmp`
files up to **10 MiB** each. Automations can continue to supply a source path.

Click an image in the table, or focus it and press Enter or Space, to open a
themed Home Assistant preview dialog. The image keeps its aspect ratio and
fits the available space without upscaling. By default, the header is the
record's timestamp formatted using Home Assistant's locale preferences.
Use a non-image field for a different header and select fields to display as
overlays:

```yaml
type: custom:custom-records-card
record_type: doorbell_visits
image_header_field: visitor
image_overlay_fields:
  - field: people_count
    label: People
  - field: notes
```

Here `visitor`, `people_count`, and `notes` are keys of fields in the record type.
Header and overlay field keys must exist and must not refer to image fields;
`timestamp` is also available as the special default header choice. Invalid
configuration is rejected.
Empty overlay values are hidden; `0` and `false` are still displayed. Overlay
text stays on one line and is truncated with an ellipsis if needed. Both image
options are also available in the visual card editor, including controls to
label, reorder, and remove overlay fields.

## Read-only example

A read-only card for a wall-mounted dashboard, showing just the last week with
no add/edit/delete actions:

```yaml
type: custom:custom-records-card
record_type: blood_pressure
show_add_record: false
show_actions: false
last: 1w
```

## Filtering

Scope a card down to only the records you care about with `filter`: a list of
single-key `field: value` conditions, ALL of which must match (records failing
any condition are hidden). Filtering happens on the server, so it also reduces
what's fetched, not just what's displayed.

```yaml
type: custom:custom-records-card
record_type: weight
title: Max's Weight
filter:
  - name: Max
```

A plain value (e.g. `name: Max`) means "equals". Prefix the value with an
operator for anything else:

| Operator | Meaning | Works on |
| --- | --- | --- |
| `==` | equals *(default if no operator given)* | all field types |
| `!=` | not equals | all field types |
| `>`, `>=`, `<`, `<=` | greater/less than (or equal) | number, datetime |

For a multi-select field, `==`/`!=` check whether the value is (or isn't) one
of the record's selected options, e.g. `tags: "!= running"` matches records
where `running` is NOT among the selected tags.

```yaml
filter:
  - systolic: "> 130"
  - category: morning
```

Note: a text value that happens to start with an operator-like symbol (e.g.
`"> 100 degrees"`) will be misread as an operator — avoid starting a text
filter value with `==`, `!=`, `>`, `>=`, `<`, or `<=`.

## Choosing which columns to show

By default the table shows every field of the record type as a column, in the
record type's own order. Use `columns` to show only a subset, in whatever order
you like — handy for record types with many fields where you only care about a
few in the at-a-glance table:

```yaml
type: custom:custom-records-card
record_type: blood_pressure
columns:
  - diastolic
  - systolic
```

`columns` only affects the table — the "add record" popup form always shows
every field. The `Timestamp` column always stays first, and the Delete column
(see `show_actions` above) isn't affected either. The visual config editor has
a picker to choose and reorder columns without editing YAML directly.
