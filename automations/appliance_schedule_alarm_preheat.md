# Appliance Schedule with Alarm Pre-heat

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Fappliance_schedule_alarm_preheat.yaml)

Runs an appliance that needs time to warm up, e.g. an espresso machine on
a smart plug:

- switches it on at up to three times of day, each on its own weekdays
  (e.g. 07:45 on workdays, 09:00 at the weekend, 14:45 every day);
- switches it on a set time before the next alarm of an Echo or a phone,
  so the coffee is ready when you get up;
- switches it off after a run time (default 2 hours), also when you
  switched it on by hand; a run time of 0 turns this off;
- optionally lets a second light or switch (e.g. the LED strip at the
  coffee bar) follow the appliance on and off.

An optional switch pauses the scheduled and alarm starts while it is off,
e.g. while you are away. Auto-off and the follower keep working.

No helper entities are required.

## Requirements

- The appliance as a `switch`, `light` or `input_boolean`.
- Optional: a timestamp sensor of the next alarm, e.g. the Alexa Media
  Player's `sensor.<echo>_next_alarm` or the Companion App's
  `sensor.<phone>_next_alarm`.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| Appliance | yes | – | The switch to run. |
| Follower | no | – | Light or switch switched on and off together with the appliance. |
| Run time | no | 2 h | Switch the appliance off after it has been on this long. 0 = never switch off automatically. |
| Start 1 / Start 1 on | no | 07:45, Mon–Fri | Time and weekdays of the first start. Leave the weekdays empty to disable it. |
| Start 2 / Start 2 on | no | 09:00, Sat–Sun | |
| Start 3 / Start 3 on | no | 14:45, every day | |
| Alarm sensor | no | – | Timestamp sensor of the next alarm. |
| Before the alarm | no | 30 min | How long before the alarm the appliance switches on. |
| Enable switch | no | – | Scheduled and alarm starts only happen while this entity is on. |
| Notify | no | – | Notify entities (e.g. phones). Short message on a scheduled or alarm start and on the run-time switch-off (not for the follower). |
| Notification title | no | – | Title of those messages, e.g. the name of the home, so you know which instance sent it. |

## How it works

1. At each start time, the appliance is switched on if today is one of
   that start's weekdays and the enable switch is on.
   If the appliance is already on, nothing happens (no second switch-on,
   no message).
2. When the alarm sensor's time minus the lead time is reached, the
   appliance is switched on (once per alarm). An unavailable or empty
   alarm sensor never triggers. As with the start times, nothing happens
   if the appliance is already on.
3. Once the appliance has been on for the run time, it is switched off,
   however it was switched on. With a run time of 0 it is never switched
   off automatically. The run time starts again whenever the appliance
   goes `unavailable`, so a plug that drops off the network often may
   never be switched off.
4. Every on/off change of the appliance is mirrored to the follower.
   Changes from or to `unavailable` are ignored, so a restart does not
   switch the follower.

## Testing checklist

1. Set Start 1 to the next minute with today's weekday → the appliance
   and the follower switch on.
2. Set the run time to one minute → both switch off a minute later.
3. Switch the appliance on by hand → the follower follows, and the run
   time still applies.
4. Turn the enable switch off and repeat step 1 → nothing happens.
5. Switch the appliance on by hand, then let a start time pass → no
   second switch-on and no message.
6. Set the run time to 0 and switch the appliance on → it stays on.

## Troubleshooting

- **The alarm start does not fire** — check that the alarm sensor shows a
  timestamp (not `unavailable`); Echo next-alarm sensors are only set
  while an alarm is active in the Alexa app.
- **The follower switches on its own** — another automation or the
  device itself switches the appliance; the follower mirrors every
  change.
