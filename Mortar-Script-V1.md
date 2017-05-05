# To SR5's:


**How to setup:**

To work, the script requires two units placed down an RTO and a mortar. In EDEN, change the mortar 'gunner' to be called mortar1, it won't work if the tube is called mortar1. Change the RTO's variable name to be RTO and you're done.


**How it works:**

Every enemy on the map is set up with the 'MPHit' eventhandler (EH). Everytime they're hit, AFTER 2 seconds (so if we ambush a patrol they wont always get the message out) a check takes place to see if the the RTO and the mortar are alive. If they're both alive then it does a further check to see who the unit is who's getting hit. If this is the RTO, the time to call in mortar support is less. If it's a normal squad/section the time is more (this is to simulate the squad/section having to go through the RTO). After that check has been done, the position of the enemy (i.e. UKSF) is then passed to the mortar and he fires. The mortar then enters a cooldown period so it can't spam mortars all the time. The position is only passed to the mortar once before it goes into 'cooldown'. This means we have the chance to move out of the way before the mortars land, the position does NOT constantly update (so its not like tracker mortars!)

**Default Values:**

Mortar cooldown = 120 seconds
Time for RTO to call in support = 90 seconds
Time for squad/section to call in support = 150 seconds

**Additional:**

- Currently, the RTO only exists for the Russian faction (as of 27/04/17) and there is only one in the EMR camo.
- Treat the 'RTO' as a company or battlegroup RTO.
- If either the mortar OR the RTO go down, the support script will exit and no longer run (obvs).
- Currently this is only set to for the opfor side i.e. only opfor factions can use the script.
- The RTO HAS to be the Russian RTO for the time being.

# Future plans:

- Enable other units to be trained as 'spotters' such as Mortar fire controllers and snipers.
- Enable multi-faction use.
- Enable multiple RTO's.
