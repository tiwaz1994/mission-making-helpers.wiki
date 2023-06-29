# Loadout

Used by the other loadout modules. This module represents a unit loadout. Multiple units can be synced to this module, which other modules then use to randomly select the loadout from.

## Overwrite loadout

Units of the same type as the ones synced to this module will have their loadout replaced by what is set on the synced loadout module. The init from the loadout module is also applied whenever this happens. This allows to essentially replace the default loadout of certain unit types. Effects units placed in 3den or during a running mission.

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/86a26c6a-81fe-46d8-8cba-ee884573712b)

How to sync:

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/e8281cb2-3d6d-459e-9809-0576d534fdcb)

## Loadout Selection

Objects synced to this module will have actions on them to select from loadouts synced to this module. Name set in the loadout module will be used in the action name to identify what you pick.

How to sync:

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/b1f78fc8-19aa-4b17-a0b7-9c75cf143c9a)

# Box

Similar to loadout module, this module represents a box and all its content.  One or more boxes should be synced to this module.

## Box Spawner

Similar to the loadout selector. Objects synced to this module will have actions to spawn boxes from the synced box modules. Name in the box module is used in the action title to identify which box will be spawned.

This will make logi people happy.

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/95a5593a-77ee-41ae-ace9-b871063d1fdb)
