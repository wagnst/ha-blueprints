# Homematic IP 6-Button Actions

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fhomematicip_6_button_actions.yaml)

Puts your own actions on the buttons of a Homematic IP wall remote, e.g. an
HmIP-WRC6, on the official **Homematic IP Cloud** integration
(`homematicip_cloud`). Each button gets an optional action for a short press
and one for a long press — e.g. scenes or routines next to the front door.

Inspired by SukramJ's
[blueprint for Homematic(IP) Local](https://github.com/SukramJ/homematicip_local/blob/789b37f30e07eefe9edefae6d774590e17f21bf4/blueprints/automation/homematicip_local-actions-for-6-button.yaml),
which uses that integration's device triggers and does not work with the
cloud integration. This one triggers on the buttons' event entities instead.

- Buttons or actions left empty do nothing, so it also fits a 2-button
  remote (HmIP-WRC2): leave buttons 3–6 empty.
- Works with any `event` entity that reports `short_release` and
  `long_press`.

No helper entities are required.

## Requirements

- Home Assistant 2026.7 or newer (`event.received` trigger).
- One `event` entity per button. The Homematic IP Cloud integration creates
  them as `event.<remote>_button_1` … `_6`, with the event types
  `short_release`, `long_press` and `long_release`.

## Inputs

Per button 1–6 (HmIP-WRC6 layout: 1 | 2 top, 3 | 4 middle, 5 | 6 bottom):

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| Button *n* event entity | no | – | The button's event entity. Empty = button unused. |
| Short press | no | – | Actions run on `short_release`. |
| Long press | no | – | Actions run on `long_press`. Some devices repeat it while the button is held. |

## How it works

1. Each button has an `event.received` trigger for `short_release` and one
   for `long_press`, with trigger ids like `button_3_short`.
2. A `choose` on the trigger id runs that button's action.
3. `mode: queued` (max 10): every press is one run, in order, and none is
   dropped while an earlier action still runs. Start long routines with
   `script.turn_on` (not by calling the script directly) so they run in the
   background and never hold up the next press.

## Testing checklist

1. Press each button briefly → its short-press action runs once.
2. Hold a button → its long-press action runs (and nothing else).
3. Press a button without an action → nothing happens, the trace shows the
   run with no action taken.
