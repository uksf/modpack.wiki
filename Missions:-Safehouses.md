Safehouses offer an easy way to create safehouses across the map using prefabs of our own design.
There are 2 modules in Eden to control safehouse creation.

## Safehouse Prefab
- This module creates a safehouse prefab from the objects placed within its area.
- Terrain objects and objects outside of the area are not considered part of the prefab.
- When manipulating the module, a purple bounding box will be drawn around the object the system will choose as the prefab anchor. A line will also be drawn from the module to the object.
- This anchor is chosen based on its bounding box volume and distance from the module. Houses and buildings are prioritised over any other objects, and the object with the largest volume closest to the module is chosen as the anchor.
- Each prefab is assigned an ID in the module attributes. This cannot be changed, but can be used to specify a particular prefab for a safehouse location module.
- Upon mission start, the prefab data is saved to memory, and all objects are deleted from the map including the module. It is therefore safe to place prefabs anywhere on the map. For best results, find a flat area out of the way of anything on the map.

### Safehouse Prefab Objects
- All objects in the prefab area have their data saved to use for creation at safehouse locations.
- A few things to note regarding these objects:
  - The anchor object is not allowed to have simulation or damage disabled. This is necessary for destruction detection.
  - Objects are created from low height to high height, to try and avoid objects on tables for examples from being placed incorrectly.
  - When creating a prefab, be cautious about placing lots of objects in very close proximity. There is no collision check on creation, and minute differences in terrain heights at a safehouse location can cause objects to clip a tiny amount, causing them to break or fly away. The system will try to detect if an object has been placed with nothing under it, and attempt to place it on top of whatever is next under it. For example, an item on a table could be placed on the table or on the ground beneath it.
  - Building states are not currently saved, so partially destroyed buildings or door settings will not be transferred when creating a prefab at a safehouse location. This is planned for the future.
  - Object inventory and ACE medical/repair settings are saved.

## Safehouse Location
- This module defines where a safehouse will be created.
- When manipulating the module, a purple bounding box will be drawn around the building the system will choose as an anchor. Both terrain buildings and placed buildings within 10m of the module are considered. If no building is found, no anchor is selected for the safehouse location.
- The module has an optional Prefab ID that can be set to specify the exact prefab used for the safehouse location.
- Upon mission start, each safehouse location has a prefab selected for it. This selection follows these rules in order:
  - If the module has a pre-selected prefab ID, try to find a building matching the prefab anchor at the safehouse location.
    - If no viable anchor is found, the prefab is created at the safehouse location.
    - If a viable anchor is found, the prefab is created around that anchor building.
  - If no nearby buildings are found, a random prefab is selected.
  - If any nearby buildings are found that have a matching anchor building in any prefab, use a random one of those matching prefabs, created around that building as the anchor.
  - If no nearby buildings are found that have a matching anchor building in any prefab, select a random prefab.
- Upon mission start, each safehouse location has its selected prefab created. If an anchor building exists, the prefab is oriented around that anchor to blend in with the map. If no anchor building exists, the direction of the safehouse location module defines the direction of the created prefab.
- Terrain objects within the same area size as the prefab are hidden at the safehouse location. _Placed objects are **NOT** hidden. Be cautious about placing objects at a safehouse location that could interfere with the prefab._

## Destroying Safehouses
- To destroy a safehouse, the anchor object must be fully destroyed.
- Upon destruction of the anchor object, all other safehouse objects are deleted.
- If the system detects the safehouse was destroyed by BLUFOR, a safehouse destroyed event is fired. This is used for area rating changes. _This detection may not work sometimes. We will assess the efficacy of the detection later._
- Safehouse destruction will generally require the use of demolition explosives (sometimes several), or an air/mortar strike.
- Once destroyed, the ruin of the safehouse anchor object is preserved at the safehouse location.

## Persistence
- Safehouses support persistence between missions, with some limitations.
- Prefabs, destroyed safehouses, and safehouse locations are saved.
- Upon persistence load, the following occurs in order:
  - Prefabs are loaded.
    - If a prefab with the same ID exists in the mission file, this takes priority over the saved data.
  - Destroyed safehouses are loaded.
    - If a safehouse location module with the same ID is found in the mission, it is deleted, meaning nothing will load there.
    - If the prefab ID for the safehouse location is not found, nothing is loaded and an error is logged to RPT.
    - Terrain objects at the safehouse location inside the same area size as the prefab are hidden at the safehouse location. Placed objects are not hidden.
    - If the safehouse location has an anchor object present, that is simply destroyed.
    - Otherwise an anchor object is created at the safehouse location in a destroyed state.
    - The loading of a destroyed safehouse does not re-trigger the safehouse destroyed event.
  - Safehouse location prefab IDs are loaded.
    - If a safehouse location module with the same ID is found in the mission, its prefab ID is overwritten with the saved prefab ID.
    - If a safehouse location module with the same ID is not found, nothing is loaded.
    - This step does not create safehouses at the locations. This is done later.
- After loading of the saved safehouse data, normal persistence data is loaded. Once this is complete, safehouse locations are created from their selected prefabs.
- Safehouse location prefab creation is performed in a FPS-safe manner, only running object creation over several frames and not loading anything if server FPS is below 20. This is the same method used in persistence loading.
- Limitations of persistent safehouses:
  - The safehouse objects are not saved via the persistence system, they are specifically excluded. This means any manipulation of objects at the safehouse (inventories etc) will not be persisted across missions.
  - Safehouses are created after persistence data is loaded. Therefore it is not recommended to disconnect inside or near a safehouse, as quick joiners could see the safehouse loaded in, or be deployed when there is no safehouse and then have the safehouse created on top of them. This also affects destroyed safehouses, as the destruction of the anchor will create some destruction effects. _(This will be fixed in the next version as of 30/10/21)_
