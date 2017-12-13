
Intended Use:

So for us, Alive is about providing a framework with which to operate in. It's in essence a 'map population' system with persistence that provides we'll say command a control at a General's level.

Setup:

Alive is capable of finding and populating its own areas on a map and is marker based. To that end, if you put a marker over Altis it will decide what is civilian and military (it further differentiates things into installations such as maritime, infrastructure etc) and will populate with whatever is defined by the SR5. The issue with this is unless you want the whole map to be covered in just infantry or just armour, its not very useful.

For our default set up the SR5 will define what spawns in each town, military installation etc. Each town needs to have a civilian placement module placed for it with a marker over the town named something appropriate (such as pyrgos, nifi etc). Make sure you then define the marker name in the AO field of the civ placement module. This will need to be repeated with military targets. To see what Alive think is military or civilian on a map, place down a marker named however you like and make sure it covers the whole map. Then, turn on the debugging (on one module at a time) and make sure the AO field has your big marker defined. When you play the mission, it will show you what it thinks is military and civilian. Once you have that info, its up to you the SR5 to decide the disposition of the enemy force (as a rule, stronger forces should be held nearer the front. You should also set up a logistics chain).

The above only covers anything actually defined as military or civilian in the maps config, some maps (and open terrain) won't have definitions. This where custom objectives come in. By default, any FOB, PB, BP, FARP, COMMS BASE or anything else you place down in the mission, should have a custom obj module placed down on it. To keep forces inside any FOBs / PBs etc you place, lower the readiness state.

The Alive mission template will already be set up in an example format so you can see how it works.

