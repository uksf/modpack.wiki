Upon uploading a mission or launching a server, the mission file will be patched and validated.
Playable slots are replaced, unless ignored.

### Ignoring missions
- The slots in an ignored mission are not patched.
- Missions can be ignored by adding the following flag to the description.ext.
- `missionPatchingIgnore = 1;`
- The value does not determine whether a mission is ignored (e.g, 0 does not change whether mission is ignored). The value is simply for a correct compile

### Ignoring placed slots
- A group of slots can be ignored where they are not removed upon patching.
- It is possible to ignore a group of playable units through the role description of any of the units.
- A single ignored slot in a group results in the whole group being ignored.
- This works in tandem with the [CBA Named Groups in Lobby](https://github.com/CBATeam/CBA_A3/wiki/Name-Groups-in-Lobby)
- If a slot's role description is not empty (`SqnLdr.Beswick.T@JSFAW`), add `@ignore` to ignore the slot. `SqnLdr.Beswick.T@JSFAW@ignore`
- If a slot's role description is empty, enter `@@ignore` to ignore the slot. This ensures the group is not renamed. `@@ignore`

### Ignoring custom loading image
- The loading image `uksf.paa` is by default replaced with the latest during mission patching
- To disable this behaviour for a mission, add the following flag to the description.ext.
- `missionImageIgnore = 1;`
- The value does not determine whether image is ignored (e.g, 0 does not change whether image is ignored). The value is simply for a correct compile

### Simple mission packing
- `missionUseSimplePack = 1;`
- Uses a simple PBO packing method (PBO manager)
- Only use this if missions will absolutely not upload without errors