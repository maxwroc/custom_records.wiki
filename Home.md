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

Home Assistant is great at recording *entity state over time*, but it has no
first-class way to log **arbitrary structured events with several fields at
once**. People usually reach for one of these and hit a wall:

- **`input_*` helpers** only hold a *current* value, not a history of entries,
  and each helper is a single field — a blood-pressure reading (systolic +
  diastolic + pulse, at one moment) can't be one atomic record.
- **Template / SQL sensors** turn everything into a single state string plus
  attributes, aren't designed for many timestamped rows, and need YAML.
- **The recorder / history** stores state changes, not hand-entered or
  multi-field data, and isn't meant for "add a row when I say so" logging.
- **Utility-meter / statistics** are numeric-only and aggregate continuously
  measured values, not discrete events you enter yourself.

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
