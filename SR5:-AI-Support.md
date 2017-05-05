## Setup

**Default Method**

This script works on 'areas.' In EDEN place down a series of area markers and change the **variable name** to area1, area2, area3 etc. Once you're happy with the areas you have covered, go into the mission folder (where the mission.sqm and description.ext are) and there is a `spawning.hpp` file. Open that up in your chosen text editor. At the bottom you'll notice a line commented out (has // at the start) that looks similar to `["area1", 3, 10, "CUP_O_RU"] call uksf_spawn_fnc_initPatrol`. The same file does tell you what each part of the array does but it's listed here also with an example:

`["area1", 3, 12, "CUP_O_RU"]`

- First part is the variable name of your marker.
- Next is the number of groups you want in the area at any one time.
- Thirdly is the 'pool' number i.e. the total number of groups that can spawn over the course of the entire mission.
- Lastly is the faction you want to spawn groups for.

Once you've made your changes to the `spawning.hpp` file, save the file and save your mission in EDEN. You can test in SP to make sure it works.

**Trigger Method**

Use this when you want to cover multiple or large areas but don't want the lag cause by large numbers of AI.

To set this up, simply copy the line in the `spawning.hpp` and paste it into a trigger. Set the trigger up so it's fired by Any Player entering it, tick the `Server Only` box, leave `Repeatable` UNTICKED.

Now, there are two places the AI can spawn. You can place an area marker as you usually would and make the trigger bigger than the area. This method is more realistic as the AI spawn just before you enter an area. This eliminates AI spawning on top of you (see first point on additional section) or behind you AND means you can spot them in advance and have to make tactical decisions - hashtag immersion. The other way is to name the trigger "area1" and have them spawn in the trigger area.

## How it works:

The idea behind this is to populate an area with random patrols who can support each other. So firstly, using this example:

`["area1", 3, 12, "CUP_O_RU"]`

3 random groups of enemy infantry belonging to the CUP Russian faction will spawn in the area and begin patrolling in a random pattern. They'll patrol in a SAFE state which means they'll be weapons down and walking in a file - [AI Behaviour link](https://community.bistudio.com/wiki/Arma_3_AI_Behavior). So along comes Capt.Bridg with his merry men and starts shooting the poor unsuspecting AI.

At this stage the AI will react as per usual with the MPHit EH executing the support script. Any other AI groups within a 500m radius of the patrol currently taking fire, will move to support. The supporting AI groups are given a seek and destroy waypoint which puts them in COMBAT mode. This means they could be slow to respond. Eventually though, they'll turn up.

If the enemy (i.e. you) are there they will engage. If the enemy have moved away, they will disengage and continue patrolling around the area until another group is shot at again.

At some point an enemy group will be wiped out. When they are, the script will spawn another random group within area1 and they will also begin patrolling. However, if there is an AI group within 500m being contacted, they'll move to support as they normally would do. This last process will repeat until until the group pool has spawned all 12 groups at which point, no more will spawn.

## Default Values:

- Spawn radius: 500m from players
- Support radius: 500m
- Patrol State: SAFE

## Additional:

***Note:** This is still in its infancy (as of 05/05/17) so to get best use requires some considerations.*

- BE AWARE: AI will spawn 500m away from players. This means if you're pool is 100 groups with 2 groups spawned at once in an area thats 200m x 200m, once you kill those two groups and sit in the area, new groups will NOT spawn. You will need to move away at least 500m.
- In CQC environments such as jungles or urban environments, lower the spawn radius value. Setting can be found here: `<mission root>/functions/spawn/fn_spawnGroup.sqf -> line 18 PLAYERSAFEDISTANCE`.
- AI Groups will also include AA groups. This means the AA threat will be constantly updated and not trackable so areas that were safe for aircraft, might become unsafe.
- Use the triggers setup for multiple objectives OR large areas.
- If you're using triggers, set the markers to be invisible. The markers you place DO NOT disappear until they're initialised. This means until you reach the trigger, there will be an area marker on the map outlining exactly where the AI spawn.
- Currently there is no despawn option and deleting enemy in Zeus will just spawn more from the pool. So if you're using multiple areas, be careful not leave lots of AI around.
- Pre-placed stuff around your objs and relying on the script for patrols is a good mix but limit the amount you pre-placed units if you plan to have lots of AI groups on the map at once.
- We've run missions where the pool has been 100 so don't worry about that number being too high.
- For us the AI group upper limit is around 25. Anymore than 25 groups spawned at once and you'll start to see performance issues.
- You can use this for any faction listed in `spawning.hpp`.

## Future plans:

- [Feature Requests](https://github.com/uksf/Modpack/issues/98) - This lists what we currently have planned (or at least would like to see).
