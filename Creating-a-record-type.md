A **record type** is one kind of thing you log (e.g. "Blood Pressure"), made
up of typed **fields** (e.g. `systolic`, `diastolic`, `pulse`).

On the Custom Records card (Settings → Devices & Services), click
**Add record type**.

## Example — "Blood Pressure"

1. Name: `Blood Pressure`.
2. Add a field: name `Systolic`, type `number`, required. Its key (used in
   automations, e.g. `fields: {systolic: 120}`) is generated automatically from
   the name — type your own instead if you want a specific one.
3. Choose **Add another field** and repeat for `Diastolic` and `Pulse`.
4. Finish — the record type is available immediately, no restart needed.

## Importing a field definition

Instead of adding fields one by one, you can paste a **JSON or YAML field
definition** into the optional **Field definition** box on the first screen,
alongside the name:

```json
{"fields": [
  {"key": "systolic", "label": "Systolic", "type": "number", "required": true},
  {"key": "diastolic", "label": "Diastolic", "type": "number", "required": true}
]}
```

A bare field list (without the surrounding `fields` object) also works. Leave
the box blank to add fields manually on the next screen instead. The whole
definition must be valid before anything is created — only the fields are
imported, not the name or other settings, and this option isn't available
when reconfiguring an existing type.

Each field accepts `key`, `label` (or `name`), `type` (defaults to `text`),
`required`, `unit`, `default`, and `options` (a string list or
comma-separated string). A missing key is generated from the label.

## Field types

`number`, `text`, `long_text`, `boolean`, `datetime`, `single_select`,
`multi_select`, `image`.

Select-type fields (`single_select` / `multi_select`) let you type a
comma-separated list of options.

For an `image` field, upload a file from the dashboard card or provide a
**filesystem path** to an already-saved image on the Home Assistant server.
The integration copies it into its own managed storage (it does not decode or
validate the image contents). See
[Adding a record](Adding-a-record#from-automations) for the
doorbell-snapshot example.

## Managing a record type

Each record type shows up as its own row directly on the integration's card,
with its own **Configure** / **Rename** / **Delete** actions — no separate
"Options" dialog to dig through.

- **Rename** — change the display name (its key stays the same).
- **Configure** — manage fields (add optional fields, edit a field's label,
  add, remove, rename, or reorder `single_select` / `multi_select` options),
  set its retention period / maximum record count, and export/import its data
  as CSV (see [importing and exporting data](Importing-and-exporting-CSV-data)).

### What can't change

A record type's and its fields' underlying **keys**, **types**, and
**requiredness** are fixed once created and cannot be changed or removed because
automations, dashboard cards, and already-stored data all reference them by
key.

Select options are editable, but removing or renaming an option does **not**
rewrite existing records: historical values remain as recorded. Removed options
are also removed from configured defaults. Update cards and automations that
refer to old option values as needed.

Record type keys use lowercase letters, numbers, and single underscores (for
example, `blood_pressure`).

## Retention & growth

Records are **kept forever by default**. If you expect to log a record type
frequently via automations, you can optionally set, per record type:

- a **retention period** (in days), and/or
- a **maximum record count**.

Configured retention, maximum-count, and warning-threshold values must be
positive whole numbers. The record-count warning is **disabled by default**.
If you configure a warning threshold, Home Assistant raises a **Repairs** entry
when the stored count reaches or exceeds it, suggesting you configure one of
the above limits. It clears automatically when the count drops below the
threshold.

Records are stored transactionally in an integration-owned SQLite database. If
its configured tables are missing or incompatible, Custom Records stops loading
instead of recreating them and raises a **Repairs** entry describing the
potential data loss.
