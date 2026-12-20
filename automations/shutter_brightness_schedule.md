# Shutter Brightness Schedule

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fshutter_brightness_schedule.yaml)

Lowers roller shutters when it gets dark outside and raises them again when
it gets light, driven by an outdoor illuminance sensor instead of fixed
times or sunrise/sunset. Typical use: a weather station on the balcony
that reports 0 lx at night and closes the shutters to a privacy position.

- Shutters in front of doors can be **guarded** by door contacts: while one
  of those doors is open, the guarded shutters are left alone, so nobody
  gets locked out on the balcony. They catch up one minute after every
  door is closed again.
- Closing never raises a shutter that is already lower, opening never
  lowers one that is already higher, so a shutter you closed fully by
  hand stays closed.
- An optional switch (e.g. an "automations" `input_boolean`) pauses
  everything while it is off.

No helper entities are required.

## Requirements

- An outdoor illuminance sensor (`sensor` with device class
  `illuminance`), e.g. a Homematic IP weather sensor.
- Covers that report and accept positions (`current_position`).
- Optional: door contacts as `binary_sensor` (`on` = open).

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| Illuminance sensor | yes | – | Outdoor illuminance sensor (lx). |
| Shutters | yes | – | The shutters to lower and raise. |
| Close below | no | 1 lx | Lower the shutters once the illuminance drops below this value. |
| Open above | no | 100 lx | Raise the shutters once the illuminance rises above this value. |
| Stable for | no | 5 min | How long the illuminance must stay beyond a threshold before the shutters move. |
| Close position | no | 20 % | Position to lower to (0 = closed, 100 = open). |
| Open position | no | 100 % | Position to raise to. |
| Delay between shutters | no | 0 s | 0 moves all shutters with one call. Above 0, they move one at a time, this many seconds apart, for actuators that drop commands sent at once (e.g. Homematic IP). |
| Door contacts | no | – | Contacts that guard the shutters below. |
| Guarded shutters | no | – | Shutters not moved while any of the door contacts is open. |
| Enable switch | no | – | The automation only acts while this entity is on. |
| Notify | no | – | Notify entities (e.g. phones). Short message when shutters moved, e.g. "Shutters down to 20 %: Bad, Schlafzimmer". |
| Notification title | no | – | Title of those messages, e.g. the name of the home, so you know which instance sent it. |

## How it works

1. The illuminance stays below *Close below* (or above *Open above*) for
   *Stable for*.
2. Every selected shutter that is above the close position (or below the
   open position) and not unavailable is a target. Guarded shutters are
   skipped while one of the doors is open.
3. The targets move to the close (or open) position in one call, or one
   at a time with *Delay between shutters* in between when that is set.
4. When the last open door has been closed for a minute, the current
   illuminance decides whether the guarded shutters catch up on a close
   or an open. Between the two thresholds nothing happens.

## Testing checklist

1. Set *Close below* above the current illuminance and *Stable for* to a
   few seconds → the shutters go to the close position.
2. Open a guarded door, repeat → the guarded shutter stays; close the door
   and wait a minute → it follows.
3. Lower one shutter fully by hand, repeat → it stays closed.
4. Turn the enable switch off → nothing moves.

## Troubleshooting

- **Nothing happens at dusk** — the illuminance must *cross* the threshold
  and stay there for *Stable for*; a sensor that never reports below
  *Close below* never triggers. Check its history.
- **A shutter is skipped** — it was already at or beyond the target
  position, unavailable, or guarded by an open door.
