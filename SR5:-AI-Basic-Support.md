## Setup
AI Support is enabled on all AI units by default.

To disable AI support on a specific unit in EDEN, open its attributes, scroll to the bottom and expand `UKSF`. Uncheck `Has support radio`.

To disable AI support on a specific unit in Zeus, place the `Toggle Unit Support` module on a unit.

## Behaviour
When a unit is hit, they will try to call for nearby friendly groups to move to support them.

Whether the unit can call for support and whether they receive support depends on a few factors:
- Unit cannot already have requested support or be in the process of requesting support.
- Unit cannot be dead after a small delay.
- Unit cannot call for support if they were hit with a suppressed weapon.
- Unit can only request support if they have a support radio, as described above.

The support group is tasked to seek and destroy the shooter's position. There are elements of randomisation based on report depth and distance between unit and shooter.

If the unit dies before they can complete the request, nearby units will take over the request, but with an information accuracy penalty.

Once a supporting group has completed their seek and destroy waypoint, they will return to their start position and patrol, if they were spawned using the AI Spawning, otherwise they will patrol around where they stop.

## Settings
#### Support - `uksf_mission_support`
`true`/`false` - `default: true` - Determines if basic AI support functionality is used

#### Support Chance - `uksf_mission_supportChance`
`0 - 50` - `default: 25` - Chance for support to be called in by AI

#### Support Distance - `uksf_mission_supportDistance`
`250 - 1500` - `default: 500` - Defines distance in metres that AI groups will support each other. Emulates short-range radio communications. Larger values could adversely affect performance.