## Setup
AI Artillery Support is enabled on all AI units by default.

To stop a specific AI unit calling in support in EDEN, open its attributes, scroll to the bottom and expand `UKSF`, uncheck `Has support radio`.

To stop a specific AI unit calling in support in Zeus, place the `Toggle Unit Support` module on a unit.

### Artillery Vehicles
Adding an artillery vehicle to be used as support can be done in two ways:
1) Add every vehicle of a specific type
    - In a preInit mission function, paste the following code and replace `CLASS NAME` with the class name of the artillery vehicle.
    - `["CLASS NAME", "init", {call FUNC(addArtillerySupportUnit)}] call CBA_fnc_addClassEventHandler;`
    - Note that this will cause every vehicle of this type to be considered for support. In addition, classes that inherit from this class will also be added.
2) Add the vehicle in its init box in EDEN.
    - Paste the below code into the artillery vehicle init box (ensure it is the vehicle, and not a unit like the gunner or driver)
    - `[this] call uksf_mission_fnc_addArtillerySupportUnit`

### Radio Units and Objects
Artillery support relies on artillery vehicles being in radio range to provide support. This works in two modes:
1) Mortars
    - calling unit must be within `uksf_mission_artillerySupportBaseDistance` of the artillery
    - OR calling unit must be within `uksf_mission_artillerySupportBaseDistance` of an RTO unit, which must be within `uksf_mission_artillerySupportRtoDistance` of the artillery
    - OR calling unit must be within `uksf_mission_artillerySupportBaseDistance` of an RTO unit, which must be within `uksf_mission_artillerySupportRtoDistance` of a mast object, which must be within `uksf_mission_artillerySupportMastDistance` of the artillery
2) Any other artillery vehicle
    - calling unit must be within `uksf_mission_artillerySupportBaseDistance` of a FO unit
	
Using excessive numbers of RTO & OF units and mast objects could decrease game performance.
    
RTO & FO units, and mast objects, are defined by the settings `uksf_mission_artillerySupportRtoBackpacksString`, `uksf_mission_artillerySupportFoBackpacksString`, `uksf_mission_artillerySupportMastObjectsString`

These must be arrays of classname strings. For example `"['Land_antenna','Land_Communication_F','acre_oe_303']"`. Note the encapsulating quotes.

## Behaviour
When a unit is hit, they will try to call for a valid artillery unit to support them.

Whether the unit can call for artillery support and whether they receive artillery support depends on a few factors:
- Unit cannot already have requested artillery support or be in the process of requesting artillery support.
- Unit cannot be dead after a small delay.
- Unit cannot call for artillery support if they were hit with a suppressed weapon.
- Unit can only request artillery support if they have a support radio, as described above.

The artillery is tasked with a fire mission on the shooter's position. There are elements of randomisation based on report depth and distance between unit and shooter.

If the unit dies before they can complete the request, nearby units will take over the request, but with an information accuracy penalty.

Once supporting artillery has finished its fire mission, it will become available for support again after 1 minute.

## Settings
#### Artillery Support - `uksf_mission_artillerySupport`
`true`/`false` - `default: true` - Determines if AI should be able to call in artillery support

#### Artillery Support Chance - `uksf_mission_artillerySupportChance`
`0 - 50` - `default: 5` - Chance for artillery to be called in by AI

#### Artillery Base Distance - `uksf_mission_artillerySupportBaseDistance`
`500 - 2000` - `default: 500` - Distance (m) to determine if artillery is in radio range. Defined as radius around unit

#### Artillery RTO Distance - `uksf_mission_artillerySupportRtoDistance`
`500 - 5000` - `default: 1000` - Distance (m) to determine if artillery is in radio range of an RTO. Defined as radius around unit

#### Artillery Mast Distance - `uksf_mission_artillerySupportMastDistance`
`500 - 10000` - `default: 2000` - Distance (m) to determine if artillery is in radio range of a mast. Defined as radius around object

#### RTO Backpacks - `uksf_mission_artillerySupportRtoBackpacksString`
`Array of classname strings` - `default: "['UK3CB_BAF_B_Bergen_OLI_JTAC_A']"` - Class names for backpacks that determine if a unit is an RTO

#### FO Backpacks - `uksf_mission_artillerySupportFoBackpacksString`
`Array of classname strings` - `default: "['UK3CB_BAF_B_Bergen_OLI_JTAC_H_A']"` - Class names for backpacks that determine if a unit is a FO

#### Mast Objects - `uksf_mission_artillerySupportMastObjectsString`
`Array of classname strings` - `default: "['Land_antenna','Land_Communication_F','acre_oe_303']"` - Class names for mast objects