# ha-blueprints

A collection of [Home Assistant](https://www.home-assistant.io/) blueprints.

Each blueprint consists of a `.yaml` file with the actual blueprint code and
a `.md` file next to it with setup and usage documentation.

## How to import a blueprint

Click the *Import Blueprint* badge of the blueprint you want to use — it
opens your own Home Assistant instance with the import dialog pre-filled
(requires [My Home Assistant](https://my.home-assistant.io/)). Alternatively,
go to **Settings → Automations & Scenes → Blueprints → Import Blueprint** in
Home Assistant and paste the blueprint's import URL.

After importing, create a new automation from the blueprint and fill in its
inputs.

## Versioning and updates

Every merged change to a blueprint automatically creates a
[GitHub release](https://github.com/wagnst/ha-blueprints/releases). The import badges point at the latest
release, so importing — or re-importing — always installs the newest
version. Home Assistant does not update imported blueprints on its own: to
update, open **Settings → Automations & Scenes → Blueprints**, click the
three-dot menu on the blueprint and choose **Re-import blueprint**.

## Automation blueprints

### [Sync Two Covers](automations/sync_two_covers.md)

Keeps two covers (e.g. roller shutters) in sync, bidirectionally. When
either cover opens, closes or stops — via wall button, UI or service call —
the other one mirrors it, including the exact position. Built-in loop
protection, no helper entities required.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fsync_two_covers.yaml)

[Code](automations/sync_two_covers.yaml) · [Documentation](automations/sync_two_covers.md) · [Community forum](https://community.home-assistant.io/t/sync-two-covers-keep-two-roller-shutters-perfectly-in-sync-bidirectional-loop-safe/1020570)

### [Open Cover on Door Open](automations/open_cover_on_door_open.md)

Opens a cover when a door is opened — e.g. a balcony door whose shutter
should rise automatically when you step outside. Acts only on the
closed → open transition and never interferes while the door stays open,
so manually lowering the cover with the door open is always respected.
Optionally memorizes the previous position and restores it after the door
is closed, unless the cover was moved in the meantime.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fopen_cover_on_door_open.yaml)

[Code](automations/open_cover_on_door_open.yaml) · [Documentation](automations/open_cover_on_door_open.md) · [Community forum](https://community.home-assistant.io/t/open-cover-on-door-open-balcony-door-raises-the-shutter-with-optional-position-restore/1020575)

### [Wine Cabinet Monitor](automations/wine_cabinet_monitor.md)

Watches a wine cabinet's temperature (and optionally humidity) sensor and
notifies you when conditions drift out of range — too warm, too cold, too
humid, too dry, the sensor going offline, or too much temperature swing
over a day. Duration guards filter normal compressor cycling and door
openings, every alert gets a recovery message, and alerts show up as
persistent notifications that clear themselves. Works with any
temperature/humidity sensor, e.g. a Shelly H&T (humidity via a 2-hour
mean helper, so compressor cycling can't suppress the alert).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fwine_cabinet_monitor.yaml)

[Code](automations/wine_cabinet_monitor.yaml) · [Documentation](automations/wine_cabinet_monitor.md)

### [Shutter Brightness Schedule](automations/shutter_brightness_schedule.md)

Lowers roller shutters to a set position when an outdoor illuminance
sensor reports dusk and raises them again at dawn. Shutters in front of
doors are guarded by door contacts and catch up once the doors are closed.
Never raises a shutter that is already lower, never lowers one that is
already higher. Optional enable switch to pause it while you are away.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fshutter_brightness_schedule.yaml)

[Code](automations/shutter_brightness_schedule.yaml) · [Documentation](automations/shutter_brightness_schedule.md)

### [Shutter Heat Protection](automations/shutter_heat_protection.md)

Lowers the shutters to a shading position during the day when it is warm
outside, warm inside and the sun is bright, and raises them again before
sunset — only the ones still at the shading position, so manual moves
win. Door contacts keep shutters in front of open doors up.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fshutter_heat_protection.yaml)

[Code](automations/shutter_heat_protection.yaml) · [Documentation](automations/shutter_heat_protection.md)

### [Appliance Schedule with Alarm Pre-heat](automations/appliance_schedule_alarm_preheat.md)

Runs an appliance that needs to warm up, e.g. an espresso machine: on at
up to three times of day on chosen weekdays and a set time before the
next Echo or phone alarm, off again after a run time. An optional light
(e.g. the coffee bar LED) follows it on and off.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fappliance_schedule_alarm_preheat.yaml)

[Code](automations/appliance_schedule_alarm_preheat.yaml) · [Documentation](automations/appliance_schedule_alarm_preheat.md)

### [Lock on Schedule](automations/lock_on_schedule.md)

Locks a door lock (e.g. a Nuki) every day at a set time, default midnight,
but only when the door contact reports the door closed. If the door is open
the lock is left alone and you get a message instead. Optional enable switch
and notification targets.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Flock_on_schedule.yaml)

[Code](automations/lock_on_schedule.yaml) · [Documentation](automations/lock_on_schedule.md)

### [Homematic IP 6-Button Actions](automations/homematicip_6_button_actions.md)

Puts your own actions on the buttons of a Homematic IP wall remote (e.g.
HmIP-WRC6 or HmIP-WRC2) on the official Homematic IP Cloud integration:
an optional action per button for a short and for a long press, triggered
by the buttons' event entities. Presses are queued, so none is dropped.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fhomematicip_6_button_actions.yaml)

[Code](automations/homematicip_6_button_actions.yaml) · [Documentation](automations/homematicip_6_button_actions.md)

## License

[MIT](LICENSE)
