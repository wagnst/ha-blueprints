# Shutter Heat Protection

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fshutter_heat_protection.yaml)

Keeps the heat out. During the day, when it is warm outside, warm inside
and the sun is bright, the shutters go down to a shading position. Around
sunset they go back up — but only the ones still at the shading position,
so a shutter you moved yourself stays where you put it.

- Three conditions must all hold: outdoor temperature, at least one
  indoor temperature, and illuminance above their thresholds.
- Shading only happens between sunrise and the reopen time, so a warm
  evening does not lower the shutters again.
- Shutters in front of doors can be **guarded** by door contacts: they are
  not lowered while one of those doors is open.
- An optional switch pauses everything while it is off.

No helper entities are required: the shading position itself marks the
shutters this blueprint lowered.

## Requirements

- An outdoor temperature sensor, one or more indoor temperature sensors
  and an outdoor illuminance sensor.
- Covers that report and accept positions (`current_position`).
- A shading position that no other automation or scene uses (default
  15 %), otherwise reopening cannot tell which shutters it lowered.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| Shutters | yes | – | The shutters to shade. |
| Outdoor temperature sensor | yes | – | |
| Outdoor temperature above | no | 24 °C | |
| Indoor temperature sensors | yes | – | Shading starts when any of them is above the indoor threshold. |
| Indoor temperature above | no | 23 °C | |
| Illuminance sensor | yes | – | |
| Illuminance above | no | 20000 lx | Only shade while the sun is this bright. |
| Shading position | no | 15 % | 0 = closed, 100 = open. |
| Reopen position | no | 100 % | |
| Reopen relative to sunset | no | `-00:30:00` | When to raise the shaded shutters (negative = before sunset). |
| Door contacts | no | – | Contacts that guard the shutters below. |
| Guarded shutters | no | – | Not lowered while any of the door contacts is open. |
| Enable switch | no | – | The automation only acts while this entity is on. |
| Notify | no | – | Notify entities (e.g. phones). Short message when shutters were shaded or raised again. |
| Notification title | no | – | Title of those messages, e.g. the name of the home, so you know which instance sent it. |

## How it works

1. Any of the three sensors stays above its threshold for 10 minutes.
2. If all three are above their thresholds, it is daytime and before the
   reopen time, every shutter above the shading position (and not guarded
   by an open door) goes to the shading position.
3. At the reopen time, every shutter that is exactly at the shading
   position goes to the reopen position. Shutters you moved are left
   alone.

Pair it with [Shutter Brightness Schedule](shutter_brightness_schedule.md):
keep the reopen time before the evening close, so the shutters come up
from shading and then go down for the night.

## Testing checklist

1. Lower the three thresholds below the current values → after 10 minutes
   the shutters go to the shading position.
2. Move one shaded shutter by hand, then run the automation's actions
   with a sunset trigger (or wait) → only the untouched ones reopen.
3. Open a guarded door before step 1 → that shutter stays up.

## Troubleshooting

- **The shutters don't go down** — all three values must be above their
  thresholds at the moment one of them crosses; check the trace for the
  `hot` variable. A threshold that is already exceeded does not re-fire
  until the value drops below and rises again.
- **A shutter doesn't come back up** — it was moved away from the shading
  position, so it is treated as set by hand.
