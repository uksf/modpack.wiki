## Setup:
AI Support is enabled on all AI units by default.

To disable AI support on a unit in EDEN, open its attributes, scroll to the bottom and expand `UKSF`. Uncheck `Has radio`.

To disable AI support on a unit in Zeus, place the `Toggle Unit Support` module on a unit.

## How it works:
Each unit when hit will try to call for support. It is designed in such a way that only valid units are able to call support, meaning most hits will exit early.

A unit will search for friendly troops in a radius of 500m around him. If he finds a compatible unit, that unit's group is tasked to seek and destroy the shooter's position. There are elements of randomisation based on report depth and distance between unit and shooter.

Each hit must pass the following checks:
- Hit unit must be local.
- Hit unit cannot be a player.
- Hit unit cannot be null.
- Hit unit group cannot have requested help before.
- Shooter cannot be in any air vehicle.
- If the shooter is in any other vehicle, it cannot be moving faster than 30 kmh.
- The shooter cannot be more than 1km from the hit unit.
- 75% chance of sending a message (to reduce number of calls in heavy firefights).
- If shooter has used a suppressed weapon, knowsAbout check needs to be completed.
- If after 1 + random 1 seconds the hit unit is dead, a message cannot be sent by them.
- If the above is the case, do a close proximity search (10m) for another unit who will send the message.
- Assume friendly units use 343 radio, so max range to find another group to task is 500m.
- To emulate inaccuracy of reports, the task position is randomised.
- The task search radius is based on the estimation of distance.
- If the message is sent by another unit, inaccuracy of report is emulated by increased randomness of search position.

Once a supporting group has completed their seek and destroy waypoint, they will return to their start position and patrol, if they were spawned using the AI Spawning.