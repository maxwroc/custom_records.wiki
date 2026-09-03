# Custom Metrics Recorder

A Home Assistant custom integration for recording your own user-defined
metrics — things Home Assistant doesn't track out of the box — and exposing
them to automations and a built-in dashboard card, without ever touching YAML.

## What it is

You define your own **record types** (e.g. "Blood Pressure") and their fields
(e.g. `systolic`, a required number) entirely through the UI. You then save
timestamped **records** against them — by hand, from the dashboard card, or
from any automation — and view them in a bundled Lovelace card.

Example use cases:

- **Blood Pressure** — log `systolic` / `diastolic` / `pulse` after each reading.
- **Fuel Cost** — log `liters`, `price_per_liter`, `paid` every fill-up.
- **Doorbell snapshot** — an automation saves a photo via `camera.snapshot`,
  then logs it here together with a "number of people" field.

## What problem it solves

Home Assistant's native helpers and sensors are great for live automation, but
they aren't built for keeping and managing a personal **log of readings** over
the long term. Custom Metrics Recorder was created to solve exactly that:

- **Keep the exact values forever.** Home Assistant's full-resolution history is
  purged after a while (10 days by default), and its *long-term statistics* only
  retain **hourly aggregates** — min/max/mean per hour — so your individual
  atomic readings are lost. Custom Metrics stores every record you add,
  unchanged and un-downsampled, for as long as you want.
- **Log readings with a custom timestamp.** Record a measurement *as of when it
  actually happened* (backfill an older reading), not just "now" like a state
  change.
- **Per-record-type retention rules.** Set how long, or how many, records to
  keep for each record type independently — instead of a single global recorder
  purge for the whole instance. See
  [retention & growth](Creating-a-Record-Type#retention--growth).
- **Easy CSV export** of a record type's data for backup or analysis, and
  **easy CSV import** to restore or bulk-load records — see
  [CSV backups](Automations-CSV-Backups).
- **One structured record instead of scattered entities.** A reading made of
  several fields (e.g. systolic + diastolic + pulse) is a single atomic record,
  not a handful of unrelated helpers that are hard to keep together and manage.

Custom Metrics Recorder gives you a proper little **multi-field, append-only
log per record type**: real timestamped rows, typed fields (numbers, text,
booleans, dates, selects, even images), stored in an integration-owned SQLite
database, all configured from the UI and available to automations, the
WebSocket API, and the dashboard card.

## Documentation

- **[Installation](Installation)** — install via HACS or manually, then add the integration.
- **How-to**
  - [Creating a record type](Creating-a-Record-Type)
  - [Creating a record](Creating-a-Record)
  - [Creating records from automations](Automations-Creating-Records)
  - [Backing up records to CSV (automations)](Automations-CSV-Backups)
  - [Adding the dashboard card](Dashboard-Card)
- **Development**
  - [Developing this integration](Development)
  - [Custom card development](Custom-Card-Development)
  - [WebSocket API reference](WebSocket-API-Reference)
