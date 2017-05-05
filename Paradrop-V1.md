# To SR5's:


## How to setup:

For this you need an area marker called DZ and an empty marker called RV. You then need a trigger which is where you will put the code to be executed. The activation can be of your choice depending on when and where you want players to be when the enemy jump in.

## How it works:

Technically due to ARMA restrictions, the AI is spawned in the air at a set height out of thin air to simulate a HALO jump. The backpack is then attached to the AI and they immediately open them.

So chronologically, the players enter a trigger which fires the script. This creates both AI and a parachute in the corner of the map. It then attaches the parachute to the AI and moves them both to a random pos in the DZ area marker. They'll then deploy their chutes and move to the ground. We tested and it haven't seen any instances of AI mid air collision yet (due to the spread).

When they land, they're all part of one group and so assemble on the group leader in the default way (AWARE in a wedge formation) - [AI Behaviour link](https://community.bistudio.com/wiki/Arma_3_AI_Behavior). They'll all then make their way to your RV marker. If they get there unhindered, they'll then just stand there so make sure the marker is somewhere appropriate for your mission.

## Default Values:

Open height: 300m (1000ft)
Default number: 40
Class: Base CUP Russian rifleman

## Additional:

- You can set multiple DZ's and RV's by adding numbers such as DZ1 DZ2 etc.
- In order for the above to work, you need to duplicate the script for each DZ. This easier to do on separate triggers.
- You can lower the height per script if you need to.
- It takes a while for the AI to descend the 300m so if you want them to actually pose a threat, have the DZ out of sight of the position they intend to attack.
- There is no aircraft on this scripts, it just spawns them in.

## Future plans:

- Multiple units jumping
- Set multiple WP's or use player position
- Set waypoint behavior
