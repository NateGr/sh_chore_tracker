# Chore Tracker Configuration Reference

## Overview

This document describes the Chore Tracker household hub and its chore subentry flow. The guided flow shows only the fields that match the selected recurrence rule.

Use the Home Assistant UI for normal setup and edits. YAML examples in this document are illustrative only.

The hub uses native Home Assistant config subentries and requires Home Assistant
2026.9.0 or newer. The first public release supports fresh installations and
existing version-3 household hubs only. Older helper/per-chore layouts are not
imported; unsupported configurations are rejected without changing their data.
Back up Home Assistant configuration and storage before installing or replacing
the package. Preserve the domain, entry version, and storage keys when moving
an existing version-3 hub between repositories.

## Configuration Methods

### UI Configuration Flow

1. Go to **Settings → Devices & Services → Integrations**.
2. Add **SmartHass Chore Tracker**. The first flow creates the household hub and its first chore.
3. Add or edit later chores from the hub's chore subentry controls.

The hub owns chore configuration and lifecycle state. Each chore is a native config subentry and appears as a device linked beneath the Chore Tracker hub.

## Configuration Options

### Basic Fields

#### Chore Name (`chore_name`)

- **Type:** String
- **Required:** Yes
- **Description:** Display name for the chore.

#### Description (`chore_description`)

- **Type:** String
- **Required:** No
- **Description:** Optional details for the chore.

#### Assigned Person (`assigned_person`)

- **Type:** Select
- **Required:** No
- **Options:** Home Assistant person entities plus `none`
- **Description:** Person responsible for the chore.

#### Snooze Duration (`snooze_days`)

- **Type:** Whole number of days, from 1 to 365
- **Default:** 3 days, including for existing chores
- **Description:** Duration used by the Snooze button and by `snooze_chore` when
  `days` is omitted. Edit the chore to change it.
- **Sensor attribute:** The main chore sensor exposes the effective value as
  `snooze_days`, including the three-day fallback for older chores. A one-off
  `days` override does not change this attribute or the saved setting.

### Common Scheduling Fields

#### Recurrence Type (`recurrence_type`)

- **Type:** Select
- **Required:** Yes
- **Options:** `interval`, `weekly`, `monthly`, `yearly`

#### Pattern Interval (`pattern_interval`)

- **Type:** Number
- **UI:** Shown for interval recurrence only; defaults to 1.
- **Service limits:** Days: 1-999; weeks/months: 1-60; years: 1-10.
- **Calendar service limits:** Weekly: 1-52; monthly: 1-60; yearly: 1-10.
- **Description:** Frequency multiplier used by the recurrence engine. The UI
  does not expose a multiplier for weekly, monthly, or yearly creation; these
  default to 1. Use the admin-only `create_chore` service for calendar schedules
  with a larger multiplier. Existing service-created multipliers are preserved
  by editing, but are not editable through those calendar forms.

#### First Occurrence Date (`first_occurrence_date`)

- **Type:** Date
- **Required:** Yes
- **Default on create:** Today
- **Default on edit:** Configured first occurrence; leaving it unchanged preserves the current runtime schedule
- **Description:** The first scheduled due date and schedule anchor.

Behavior:

- Create flow rejects past dates.
- If the selected date does not match the recurrence rule, the integration rolls it forward to the next valid occurrence.
- In edit flow, leaving the value unchanged preserves the current schedule.
- Changing the value reanchors the schedule and clears transient snooze or skip state.

## Household Entities

The hub exposes these entities in the automatically created **Overall summary** group:

- `sensor.chores_next_due`: signed days until the nearest scheduled chore; attributes identify the chore and due date.
- `sensor.chores_overdue_count`: current overdue chore count. A value greater than zero indicates overdue chores.
- `calendar.chores`: read-only all-day chore calendar, generated from the current schedules.

On the next integration load, generic summary IDs such as `sensor.chore_tracker` and `sensor.chore_tracker_2` are migrated to these defaults. Custom entity IDs are preserved; occupied defaults receive a numeric suffix. Update dashboards and automations that reference the old generic IDs. The redundant "Any chore overdue" binary sensor is removed; use the overdue count instead.

Existing hubs receive the summary group automatically on their next load, without recreating chores. The summary device moves into this group instead of appearing under "Devices that don't belong to a sub-entry". The integration includes local Smart Hass branding; restart Home Assistant and refresh the browser after updating to load the icon.

## Calendar Behavior

Select the household calendar in Home Assistant's Calendar view or a calendar
dashboard card. Default entity IDs may receive numeric suffixes if occupied;
custom IDs are preserved across reloads.

The integration generates events on demand for the requested date range. Each
chore starts from its actual `next_due_date`; subsequent events are labelled
`(projected)` and assume completion on every scheduled date. Event details include
the chore description, assigned person entity ID when assigned, and the projection
assumption. All-day events occupy their local due date, with an exclusive end on
the following date.

There is no fixed count or short projection horizon. Intervals advance from each
hypothetical completion; weekly, monthly, and yearly rules reuse the existing
recurrence engine, including end-of-month and leap-day behavior.

Month and year intervals must be whole numbers; day and week intervals may be
fractional. If an existing schedule has an invalid interval, the integration
keeps its actual due date on the calendar, omits that chore's projections, and
logs a warning identifying the chore. Edit its schedule to correct the interval;
the integration does not silently alter saved schedules. Other chores remain
visible. Complete, Skip, and Reset report an error without changing the chore
until its invalid schedule is corrected.

An overdue occurrence stays on its original due date, even outside the current
view; projected dates continue from that anchor without changing its overdue
state. Complete and skip advance the actual `next_due_date`, so the next real
occurrence remains visible despite a temporary `complete` or `skipped` status.
Snooze shifts the anchor; undo and restore reinstate the previous anchor.
Reassignment and schedule edits update event details/dates, and deleting a chore
removes its events.

The calendar entity's `on` state means at least one actual or projected event is
active today; it is not a due/overdue status indicator. Use calendar event queries
for the full list of simultaneous chores, rather than the entity's single
current/next-event attributes.

Events are read-only: use chore buttons/services/subentry controls to make changes.
Projections are not additional tasks, committed due dates, historical completions,
or evidence that anything was completed. Calendar triggers may fire for projected
events; use the existing chore sensors/services for authoritative notifications.

The calendar is automatically added to new and existing configured hubs. Reload
and restart preserve its identity and regenerate events from persisted chore state.
Removing the hub removes the calendar; no independent Local Calendar integration
or calendar storage is created. Remove the configured hub before uninstalling the
integration files.

## Chore Device Controls

Each chore device includes four button entities alongside its sensor:

- **Complete** marks the chore complete and calculates the next due date.
- **Snooze** postpones the chore by its configured snooze duration. Use the `snooze_chore` action to override the duration or specify a reason.
- **Skip** skips the current occurrence and moves to the next scheduled one.
- **Reset next due date** recalculates the due date from the last completion or first occurrence and clears snooze and skip overrides.

These controls are available on the chore's device page and can be added to dashboards. They do not modify Home Assistant's standard sensor more-info popup. The overall summary device has no chore action buttons.

## Pattern-Specific Fields

### Interval Recurrence

#### Interval Unit (`interval_unit`)

- **Type:** Select
- **Required:** When `recurrence_type=interval`
- **Options:** `days`, `weeks`, `months`, `years`

### Weekly Recurrence

#### Weekly Days (`weekly_days`)

- **Type:** Multi-select
- **Required:** When `recurrence_type=weekly`
- **Options:** monday, tuesday, wednesday, thursday, friday, saturday, sunday

### Monthly Recurrence

#### Monthly Rule Type (`monthly_mode`)

- **Type:** Select
- **Required:** When `recurrence_type=monthly`
- **Options:** `day_of_month`, `ordinal_weekday`

#### Monthly Day (`monthly_day`)

- **Type:** Number
- **Required:** When `recurrence_type=monthly` and `monthly_mode=day_of_month`
- **Range:** 1-31
- **Description:** Numeric day of month with smart end-of-month overflow.

#### Monthly Ordinal (`monthly_ordinal`)

- **Type:** Select
- **Required:** When `recurrence_type=monthly` and `monthly_mode=ordinal_weekday`
- **Options:** `first`, `second`, `third`, `fourth`, `fifth`, `last`

#### Monthly Weekday (`monthly_weekday`)

- **Type:** Select
- **Required:** When `recurrence_type=monthly` and `monthly_mode=ordinal_weekday`
- **Options:** monday, tuesday, wednesday, thursday, friday, saturday, sunday

Monthly ordinal rules support patterns such as the 1st Monday, 3rd Wednesday, 5th Sunday, and last Friday. For `5th` weekday rules, months without a fifth matching weekday are skipped until the next valid month.

### Yearly Recurrence

#### Yearly Month (`yearly_month`)

- **Type:** Select
- **Required:** When `recurrence_type=yearly`
- **Options:** 1-12

#### Yearly Day (`yearly_day`)

- **Type:** Number
- **Required:** When `recurrence_type=yearly`
- **Range:** 1-31

## Entity State Contract

### Sensor State

The primary sensor state is a **signed integer** representing days until the chore is due.

| Value | Meaning |
|-------|---------|
| Negative (e.g. `-3`) | Overdue by that many days |
| `0` | Due today |
| Positive (e.g. `7`) | Due in that many days |

The state has unit `d` (days) and state class `measurement`.

The `original_due_date` attribute reports the scheduled date before the first
snooze of the current occurrence, or `next_due_date` if it has not been
snoozed. It is informational only: scheduling, status, sensor state, and
`days_until_due` continue to use `next_due_date`. Completing, skipping, resetting
or reanchoring advances or clears the snooze baseline; restoring a skipped
occurrence also restores its baseline. Snoozes made before this feature cannot
recover the original date.

### `status` Attribute

The `status` attribute carries the chore's lifecycle string value.

| Value | Meaning |
|-------|---------|
| `pending` | Scheduled but not yet due |
| `due` | Due today |
| `overdue` | Past due date |
| `snoozed` | Temporarily deferred |
| `skipped` | Current instance skipped |
| `complete` | Marked complete, awaiting next recurrence |

Complete and skipped statuses normally roll back to pending after calendar
rollover, or to due/overdue when appropriate. The coordinator reevaluates status
every 15 minutes and after chore actions. A skip can still be restored for up to
24 hours after the latest skip, even after its visible status has changed.

Use `status` in automations where you previously checked the entity state directly:

```yaml
# Old (no longer works — state is now an integer)
condition:
  alias: "Chore is overdue"
  condition: state
  entity_id: sensor.chore_vacuum
  state: "overdue"

# New
condition:
  alias: "Chore is overdue"
  condition: template
  value_template: "{{ state_attr('sensor.chore_vacuum', 'status') == 'overdue' }}"
```

### `integration_domain` Attribute

Every chore entity exposes `integration_domain: sh_chore_tracker`. Use this for reliable entity filtering that survives entity renames.

### Recurrence Attributes

The chore sensor records the full recurrence definition so the schedule can be
reconstructed from history: `recurrence_type` and `pattern_interval`, plus the
type-specific attributes below.

| `recurrence_type` | Additional attributes |
|---|---|
| `interval` | `interval_unit` |
| `weekly` | `weekly_days` (list) |
| `monthly` | `monthly_mode`, then `monthly_day` (`day_of_month`) or `monthly_ordinal` and `monthly_weekday` (`ordinal_weekday`) |
| `yearly` | `yearly_month`, `yearly_day` |

### Recommended auto-entities Filter

```yaml
type: custom:auto-entities
card:
  type: entities
filter:
  include:
    - attributes:
        integration_domain: sh_chore_tracker
sort:
  method: state
  numeric: true
```

This shows all chore entities sorted by `days_until_due` (most overdue first).

To show only overdue chores (`below: 0`):

```yaml
type: custom:auto-entities
card:
  type: entities
filter:
  include:
    - attributes:
        integration_domain: sh_chore_tracker
      state: "< 0"
sort:
  method: state
  numeric: true
```



## Configuration Examples

These dictionaries illustrate stored configuration, not supported
`configuration.yaml` setup. Choose a first date today or later when creating a
chore; fixed dates below are illustrative. Calendar multipliers greater than
one require the admin-only `create_chore` service, not the current calendar UI.

### Daily Chore

```yaml
chore_name: "Check mail"
recurrence_type: "interval"
pattern_interval: 1
interval_unit: "days"
first_occurrence_date: "2026-06-01"
```

### Weekly Chore

```yaml
chore_name: "Mow lawn"
recurrence_type: "weekly"
pattern_interval: 1
weekly_days: ["saturday"]
first_occurrence_date: "2026-06-06"
```

### Quarterly Day-of-Month Chore

```yaml
chore_name: "Service HVAC"
recurrence_type: "monthly"
pattern_interval: 3
monthly_mode: "day_of_month"
monthly_day: 1
first_occurrence_date: "2026-07-01"
```

### Monthly Ordinal Chore

```yaml
chore_name: "Replace filter"
recurrence_type: "monthly"
pattern_interval: 1
monthly_mode: "ordinal_weekday"
monthly_ordinal: "first"
monthly_weekday: "monday"
first_occurrence_date: "2026-06-01"
```

### Yearly Chore

```yaml
chore_name: "Tax preparation"
recurrence_type: "yearly"
pattern_interval: 1
yearly_month: 4
yearly_day: 15
first_occurrence_date: "2027-04-15"
```

## Validation Rules

### Required Fields

- `chore_name`
- `recurrence_type`
- `pattern_interval` in the interval UI; other UI recurrence forms default to 1
- `first_occurrence_date`

### Conditional Requirements

- When `recurrence_type=interval`: `interval_unit`
- When `recurrence_type=weekly`: `weekly_days`
- When `recurrence_type=monthly` and `monthly_mode=day_of_month`: `monthly_day`
- When `recurrence_type=monthly` and `monthly_mode=ordinal_weekday`: `monthly_ordinal` and `monthly_weekday`
- When `recurrence_type=yearly`: `yearly_month` and `yearly_day`

### Smart Overflow and Normalization Rules

- Monthly day-of-month rules use the last day of the month when the chosen day does not exist.
- Monthly `fifth` weekday rules skip months that do not contain that fifth weekday.
- Yearly February 29 rolls to February 28 in non-leap years.
- First occurrence and reset dates are normalized forward to the next valid occurrence when necessary.

## Reset Service Contract

The `reset_next_due_date` service accepts only `entity_id`. It recalculates from
the last completion, or from the configured first occurrence if never completed,
and clears snooze/skip and undo overrides without erasing completion history.
A past result remains overdue. There is no replacement-date parameter. To
reanchor a schedule, edit its first occurrence through the chore subentry flow.

## Related Documentation

- [Service Reference](service-reference.md)
- [Contributor Guide](../CONTRIBUTING.md)
- [Maintainer Guide](maintainer.md)
