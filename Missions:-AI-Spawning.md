## Setup
**Default Method**

In `EDEN > Modules > UKSF` is a new module, `Spawn Area`. Place this down to define an area for AI spawning.
- Use the area edit tool to change the size of the area.
- The `Max Spawned Groups` attribute defines how many AI groups will be spawned at any one time in the area.
- The `Group Pool Size` attribute defines how many AI groups will ever spawn in this area.
- The `Faction Class Name` attribute defines the faction used. This must be a class name of a [valid faction](https://github.com/uksf/modpack/wiki/SR5:-Spawn-factions).

The default behaviour is for AI spawning to begin immediately.
Trigger integration for this module is WIP.

**Trigger Method**

Use this method when AI do not need to be spawned immediately.

In EDEN place down an area marker and change the **variable name** to something unique (`area1, area2, etc`). Make sure the marker is invisible before you finish and package the mission.

Set the trigger up so it's fired by `Any Player` entering it, tick the `Server Only` box, and ensure `Repeatable` is UNTICKED.

In the Trigger `On Activation`, paste the following: `[thisTrigger, 4, 8, "CUP_O_RU"] call uksf_mission_fnc_initPatrol;`

In the array, you need to change the second, third, and fourth values to determine the spawn area behaviour. These correspond to the attributes in the Spawn Module above.

**Legacy method**

The previous method of using the `spawning.hpp` file is still supported, however you will need to create a file `initServer.sqf` in the root of your mission folder, and paste the calls to `uksf_mission_fnc_initPatrol` in there.

Please note the change to the function name.

## How it works:
The idea behind this is to populate an area with random patrols who can support each other. So firstly, using this example:

`["area1", 3, 12, "CUP_O_RU"]`

3 random groups of enemy infantry belonging to the CUP Russian faction will spawn in the area and begin patrolling in a random pattern. They'll patrol in a SAFE state which means they'll be weapons down and walking in a file - [AI Behaviour link](https://community.bistudio.com/wiki/Arma_3_AI_Behavior). So along comes Capt.Bridg with his merry men and starts shooting the poor unsuspecting AI.

At this stage the AI will react as per usual with the support functions. Any other AI groups within a 500m radius of the patrol currently taking fire will move to support. The supporting AI groups are given a seek and destroy waypoint which puts them in COMBAT mode. This means they could be slow to respond. Eventually though, they'll turn up.

If the enemy (i.e. you) are there they will engage. If the enemy have moved away, they will disengage and continue patrolling around the area until another group is shot at again.

At some point an enemy group will be wiped out. When they are, the script will spawn another random group within area1 and they will also begin patrolling. However, if there is an AI group within 500m being contacted, they'll move to support as they normally would do. This last process will repeat until until the group pool has spawned all 12 groups at which point, no more will spawn.

## Additional:
***Note:** This is still in its infancy (as of 05/05/17) so to get best use requires some considerations.*

- BE AWARE: AI will spawn 300m away from players. This means if your pool is 100 groups with 2 groups spawned at once in an area of 200m x 200m, once you kill those two groups and sit in the area, new groups will NOT spawn. You will need to move away at least 300m.
- AI Groups will also include AA groups. This means the AA threat will be constantly updated and not trackable so areas that were safe for aircraft, might become unsafe.
- Use the triggers setup for multiple objectives OR large areas.
- If you're using triggers, set the markers to be invisible. The markers you place DO NOT disappear until they're initialised. This means until you reach the trigger, there will be an area marker on the map outlining exactly where the AI spawn.
- Currently there is no despawn option and deleting enemy in Zeus will just spawn more from the pool. So if you're using multiple areas, be careful not leave lots of AI around.
- Pre-placed stuff around your objs and relying on the script for patrols is a good mix but limit the amount you pre-placed units if you plan to have lots of AI groups on the map at once.
- We've run missions where the pool has been 100 so don't worry about that number being too high.
- For us the AI group upper limit is around 25. Anymore than 25 groups spawned at once and you'll start to see performance issues.
- You can use this for any faction listed in [SR5: Spawn factions](https://github.com/uksf/modpack/wiki/SR5:-Spawn-factions).

## Future plans:
- [Feature Requests](https://github.com/uksf/Modpack/issues/98) - This lists what we currently have planned (or at least would like to see).
