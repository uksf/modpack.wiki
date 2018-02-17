
Intended Use:

So for us, Alive is about providing a framework with which to operate in. It's in essence a 'map population' system with persistence that provides we'll say command a control at a General's level.

Setup:

Alive is capable of finding and populating its own areas on a map and is marker based. To that end, if you put a marker over Altis it will decide what is civilian and military (it further differentiates things into installations such as maritime, infrastructure etc) and will populate with whatever is defined by the SR5. The issue with this is unless you want the whole map to be covered in just infantry or just armour, its not very useful.

For our default set up the SR5 will define what spawns in each town, military installation etc. Each town needs to have a civilian placement module placed for it with a marker over the town named something appropriate (such as pyrgos, nifi etc). Make sure you then define the marker name in the AO field of the civ placement module. This will need to be repeated with military targets. To see what Alive think is military or civilian on a map, place down a marker named however you like and make sure it covers the whole map. Then, turn on the debugging (on one module at a time) and make sure the AO field has your big marker defined. When you play the mission, it will show you what it thinks is military and civilian. Once you have that info, its up to you the SR5 to decide the disposition of the enemy force (as a rule, stronger forces should be held nearer the front. You should also set up a logistics chain).

The above only covers anything actually defined as military or civilian in the maps config, some maps (and open terrain) won't have definitions. This where custom objectives come in. By default, any FOB, PB, BP, FARP, COMMS BASE or anything else you place down in the mission, should have a custom obj module placed down on it. To keep forces inside any FOBs / PBs etc you place, lower the readiness state.

The Alive mission template will already be set up in an example format so you can see how it works.

'Networks' to consider, pick the appropiate:

- AA Defence network - Consisting of SAM sites and forward radar sites that consist of RADARs (spinny cup ones) and some sort of AA vehicle that actually does the Radar bit. Ensure RADAR is set to active and all the data links and sensor boxes are ticked. SAM sites should be sited rearward. Can still use AA vehicles in their standalone role of needed.

- FOB / PB network - 1 FOB should support 2 or 3 PBs. FOB's can be more heavily manned with PB's providing most of the ambient patrolling. Best practice here is to place a custom obj with say 2 patrols with 100% readiness. Place PB and FOB units manually as ALIVE is notorious for leaving places undefended.

- Logistics network - We won't use AI Commander persistence as its too inflexible for what we need, to that end the SR5 will handle logistics. Have a couple of serious / major logistics bases (serious numbers of ammo, vehicles and assets) or more medium ones with forward deployed logistic bases (ammo dumps and such like). If needs be have several logistical convoys running between these areas with waypoints set to timers at each end (manual - alive wont do this for us).

- Comms Network - Purely cosmetic at this time, won't actually have any real time affect but SR5's can decide that anything out side of a given area won't respond due to comms being down thus isolating units. Can consist of Comms stations / camps, rebroadcast posts and even Command Posts.