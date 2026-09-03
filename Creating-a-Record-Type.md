# Creating a record type

A **record type** is one kind of thing you log (e.g. "Blood Pressure"), made
up of typed **fields** (e.g. `systolic`, `diastolic`, `pulse`).

On the Custom Metrics Recorder card (Settings → Devices & Services), click
**Add record type**.

## Example — "Blood Pressure"

1. Name: `Blood Pressure`.
2. Add a field: name `Systolic`, type `number`, required. Its key (used in
   automations, e.g. `fields: {systolic: 120}`) is generated automatically from
   the name — type your own instead if you want a specific one.
3. Choose **Add another field** and repeat for `Diastolic` and `Pulse`.
4. Finish — the record type is available immediately, no restart needed.

## Field types

`number`, `text`, `long_text`, `boolean`, `datetime`, `single_select`,
`multi_select`, `image`.

Select-type fields (`single_select` / `multi_select`) let you type a
comma-separated list of options.

The `image` type stores a **filesystem path** to an already-saved image; the
integration copies it into its own managed storage (it does not decode or
validate the image contents). See
[Creating records from automations](Automations-Creating-Records) for the
doorbell-snapshot example.

## Managing a record type

Each record type shows up as its own row directly on the integration's card,
with its own **Configure** / **Rename** / **Delete** actions — no separate
"Options" dialog to dig through.

- **Rename** — change the display name (its key stays the same).
- **Configure** — manage fields (add optional fields, edit a field's label,
  append new options to an existing `single_select` / `multi_select` field),
  set its retention period / maximum record count, and export/import its data
  as CSV (see [CSV backups](Automations-CSV-Backups)).

### What can't change

A record type's and its fields' underlying **keys**, **types**, and
**requiredness** are fixed once created and cannot be changed or removed —
existing select options can only be added to, never removed — because
automations, dashboard cards, and already-stored data all reference them by
key.

Record type keys use lowercase letters, numbers, and single underscores (for
example, `blood_pressure`).

## Retention & growth

Records are **kept forever by default**. If you expect to log a record type
frequently via automations, you can optionally set, per record type:

- a **retention period** (in days), and/or
- a **maximum record count**.

Configured retention, maximum-count, and warning-threshold values must be
positive whole numbers. If a record type's stored count grows past a
configurable warning threshold (5,000 by default), Home Assistant raises a
**Repairs** entry suggesting you configure one of the above — it clears
automatically once the count drops back down.

Records are stored transactionally in an integration-owned SQLite database. If
its configured tables are missing or incompatible, Custom Metrics stops loading
instead of recreating them and raises a **Repairs** entry describing the
potential data loss.
