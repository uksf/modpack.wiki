The default loadouts accessible through the load menu in Arsenal can be configured per mission in `CfgLoadouts.hpp`.

## Exporting Loadouts
- If the mission is for a main op, the loadouts must be compatible with the gear used on Saturdays.
- To get the arsenal with gear on Saturdays, download the mission template and run in multiplayer.
- Create the loadout in Arsenal and load it onto yourself.
- Run `copyToClipboard str (getUnitLoadout player)` in the debug console.
- **IMPORTANT** Paste the output array into notepad, and replace all instances of `"` with `'`.
- In the `CfgLoadouts.hpp` file of your mission, delete the comment lines to enable the loadouts.
- Add a loadout with a unique class name, e.g `uksf_arsenal_loadout_1paraBreacher`, a relevant name, and the formatted loadout pasted from notepad.
- These will then be accessible in the load menu in arsenal. If the same class name as an existing loadout is in CfgLoadouts, the mission version will be used.

### Example CfgLoadouts.hpp
```
class uksf_arsenal_loadouts {
    //Example - This will overwrite the default modpack loadout (same class name)
    class uksf_arsenal_loadout_1paraBreacher {
        name = "1 Para: Breacher";
        loadout = "[['UK3CB_BAF_L85A2_RIS','','UK3CB_BAF_LLM_Flashlight_Black','UK3CB_BAF_SpecterLDS_Dot_3D',['UK3CB_BAF_556_30Rnd_T',30],[],''],[],[],['UK3CB_BAF_U_CombatUniform_MTP_1Para',[['ACE_CableTie',2],['ACE_Flashlight_XL50',1],['ACE_EarPlugs',1],['ACE_MapTools',1],['ACRE_PRC152',1]]],['UK3CB_BAF_V_Osprey_Rifleman_E',[['B_IR_Grenade',2,1],['SmokeShell',3,1],['HandGrenade',4,1],['UK3CB_BAF_556_30Rnd_T',4,30],['UK3CB_BAF_12G_Pellets',3,8],['SmokeShellBlue',1,1]]],['UK3CB_BAF_B_Bergen_MTP_PointMan_L_A',[['ACE_packingBandage',10],['UK3CB_BAF_HMNVS',1],['UK3CB_BAF_556_30Rnd_T',5,30],['UK3CB_BAF_12G_Pellets',3,8]]],'UK3CB_BAF_H_Mk7_Camo_B','',[],['ItemMap','ItemGPS','ItemRadioAcreFlagged','ItemCompass','ACE_Altimeter','']]";
    };

    //Example - This will add a new loadout
    class uksf_arsenal_loadout_1paraSpecialSnowflake {
        name = "1 Para: Special Snowflake";
        loadout = "[['UK3CB_BAF_L85A2_RIS','','UK3CB_BAF_LLM_Flashlight_Black','UK3CB_BAF_SpecterLDS_Dot_3D',['UK3CB_BAF_556_30Rnd_T',30],[],''],[],[],['UK3CB_BAF_U_CombatUniform_MTP_1Para',[['ACE_CableTie',2],['ACE_Flashlight_XL50',1],['ACE_EarPlugs',1],['ACE_MapTools',1],['ACRE_PRC152',1]]],['UK3CB_BAF_V_Osprey_Rifleman_E',[['B_IR_Grenade',2,1],['SmokeShell',3,1],['HandGrenade',4,1],['UK3CB_BAF_556_30Rnd_T',4,30],['UK3CB_BAF_12G_Pellets',3,8],['SmokeShellBlue',1,1]]],['UK3CB_BAF_B_Bergen_MTP_PointMan_L_A',[['ACE_packingBandage',10],['UK3CB_BAF_HMNVS',1],['UK3CB_BAF_556_30Rnd_T',5,30],['UK3CB_BAF_12G_Pellets',3,8]]],'UK3CB_BAF_H_Mk7_Camo_B','',[],['ItemMap','ItemGPS','ItemRadioAcreFlagged','ItemCompass','ACE_Altimeter','']]";
    };
};
```