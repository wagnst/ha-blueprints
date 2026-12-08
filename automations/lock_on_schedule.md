# Lock on Schedule

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwagnst%2Fha-blueprints%2Freleases%2Flatest%2Fdownload%2Flock_on_schedule.yaml)

Locks a door lock, e.g. a Nuki smart lock, at a set time every day (default
midnight) — but only when the door contact reports the door **closed**.

- If the door is open, or its contact is unavailable, the lock is left alone
  and the notify targets are told, so the bolt never shoots out into an open
  door.
- Optionally (**Lock when the contact is unknown**) it also locks when the
  contact reports neither open nor closed. A Nuki's door contact over MQTT
  reads `unknown` after every Home Assistant restart until the door moves; with
  the option off, such a night leaves the door unlocked. An open door is still
  never locked.
- A lock that is already locked is not touched and nobody is messaged.
- An optional enable switch pauses it; leave it empty to lock every day.

No helper entities are required.

## Requirements

- The lock as a `lock` entity.
- A door contact as a `binary_sensor` (`on` = open), e.g. the Nuki door
  sensor.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| Lock | yes | – | The lock to lock. |
| Door contact | yes | – | Binary sensor of the door (`on` = open). |
| Time | no | 00:00 | When to lock every day. |
| Enable switch | no | – | Lock only while this entity is on. |
| Lock when the contact is unknown | no | off | Also lock when the contact is unknown or unavailable (never when it reports open). |
| Notify | no | – | Notify entities told when the door was locked or could not be locked. |
| Notification title | no | – | Title of those messages, e.g. the name of the home. |

## How it works

1. At the set time, if the enable switch (when set) is on and the lock is not
   locked already:
2. door closed → `lock.lock`, message "Front door locked (00:00).";
3. contact unknown/unavailable and **Lock when the contact is unknown** on →
   `lock.lock`, message "Front door locked (00:00), door contact unknown.";
4. otherwise (door open, or contact unknown with the option off) → no lock,
   message "Front door not locked: the door is open."

## Testing checklist

1. Set the time to the next minute with the door closed and the lock
   unlocked → it locks, you get the message.
2. Repeat with the door open → it stays unlocked, you get the "not locked"
   message.
3. Repeat with the lock already locked → nothing happens.
