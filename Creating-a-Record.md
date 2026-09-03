# Creating a record

Once you've [created a record type](Creating-a-Record-Type), you can add
records to it in three ways: from the dashboard card, by hand from Developer
Tools, or [from an automation](Automations-Creating-Records).

## From the dashboard card

Add the [dashboard card](Dashboard-Card) for a record type. Its **Add record**
button opens a popup form. Required fields are marked with `*`, configured
defaults are pre-filled, and Enter submits the form.

## Manually, via Developer Tools

Developer Tools → Actions → call `custom_metrics.add_record`:

```yaml
action: custom_metrics.add_record
data:
  record_type: blood_pressure
  fields:
    systolic: 120
    diastolic: 80
    pulse: 65
```

Enable **Response data** to see the stored record (its generated `id` and
`timestamp` plus your fields).

## Deleting a record

Delete individual records from the card's per-row actions menu (⋮ → Delete,
behind a confirmation), or programmatically via the
[`custom_metrics/delete_record`](WebSocket-API-Reference) WebSocket command.
