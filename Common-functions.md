## addACEItems

**Description:**
Add some basic ACE medical items to a unit, values right now hardcoded due to lazyness

**Parameters:**
- unit: OBJECT - the unit to add ACE medical items to

**Returns:**
success: BOOLEAN - true on success, false otherwise

**Examples:**

1. 
```
this call twz_common_fnc_addACEItems;
```

**Author:** Tiwaz

## addDestroyWithFireAction

**Description:**
Adds action to destroy object with fire grenade (AN M14 from ACE)

**Parameters:**
- object: OBJECT - the object the action should be attached to

**Returns:**
nothing

**Examples:**

1. 
```
this call twz_common_fnc_addDestroyWithFireAction;
```

**Author:** Tiwaz

## addToCargo

**Description:**
Add any item to cargo

**Parameters:**
- item: STRING - type of item
- container: OBJECT - container to add items into
- amount: NUMBER - amount of items to add

**Returns:**
nothing

**Examples:**

1. 
```
["toolkit",_box,2] call twz_common_fnc_addToCargo;
```

**Author:** Tiwaz

## distanceToClosestPlayer

**Description:**
Returns distance to closest player from position

**Parameters:**
- _pos - position

**Returns:**
NUMBER - distance

**Examples:**

1. 
```
[0,0,0] call twz_common_fnc_distanceToClosestPlayer;
```

**Author:** Tiwaz

## endMissionWithOutro

**Description:**
Plays an outro video and then ends the mission

**Parameters:**
- path: STRING - relative path to video in mission folder.
- message: STRING - message shown to players on mission ending screen

**Returns:**
NOTHING

**Examples:**

1. 
```
["intro.ogv","Ending"] call twz_common_fnc_endMissionWithOutro;
```

**Author:** Tiwaz

## fillInventory

**Description:**
Fills up a units inventory with ammo based on what he already has

**Parameters:**
- unit: OBJECT - the unit which inventory should be filled up

**Returns:**
TODO

**Examples:**

1. 
```
this call twz_common_fnc_fillInventory
```

**Author:** Tiwaz

## forceFace

**Description:**
Forces certain face on playable unit. Persists through respawn.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
[this,_faceClass] call twz_common_fnc_forceFace;
```

**Author:** Tiwaz

## getPosWithinConstraints

**Description:**
Gets a position with direction between dirFrom and dirTo, 
	at least distance away from pos and at least center away from nearest player

**Parameters:**
- pos: ARRAY format position - center position
- distance: NUMBER - distance
- dirFrom: NUMBER - direction
- dirTo: NUMBER - direction

**Returns:**
TODO

**Examples:**

1. 
```
[pos,distance,from,to] call twz_common_fnc_getPosWithinConstraints;
```

**Author:** Tiwaz

## nearPlayer

**Description:**
Check whether these are any players within a certain distance of a unit.

**Parameters:**
- _pos     - the entity to check the distance from. <OBJECT>
- _distance - the desired distance. <NUMBER>

**Returns:**
true if there are any players within the given distance of the position, false if there aren't. <BOOLEAN>

**Examples:**

1. 
```
[pos, distance] call twz_common_fnc_nearPlayer;
```

**Author:** Tiwaz

## quickTravel

**Description:**
Teleports a group of players with a transition.

**Parameters:**
- group: GROUP - the group to teleport
- destination: ARRAY - format position - the position to teleport them to
- text : STRING - text to display to the players during transition

**Returns:**
TODO

**Examples:**

1. 
```
Example for calling it from zeus init (select local)
	[_this,[12782,8474.84,0],"Some time later"] call twz_common_fnc_quickTravel;
```

**Author:** Tiwaz

## quickTravelClient

**Description:**
Teleports local client with fancy transition
	Fades out, shows text and teleports the player before fading back in again.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
[[0,0,0],"Fancy Text",5,"outro_Truck"] call twz_common_fnc_quickTravelClient;
```

**Author:** Tiwaz

## randomSpreadPosInArea

**Description:**
Gets somewhat evenly distributet random positions in an area

**Parameters:**
- center: ARRAy format pos - center position of the area
- area: ARRAY format area - area to search in
- count: NUMBER - number of random positions to get

**Returns:**
TODO

**Examples:**

1. 
```
[[0,0,0],[100,100,0,true],10] call twz_common_fnc_randomSpreadPosInArea;
```

**Author:** Tiwaz

## saveTeleportGroup

**Description:**
Teleports a group safely (attempting to avoid spawning them inside objects)

**Parameters:**
- group: GROUP - group that will be teleportet
- pos: ARRAY format position - target position

**Returns:**
nothing

**Examples:**

1. 
```
[group player,[0,0,0]] call twz_common_fnc_saveTeleportGroup;
```

**Author:** Tiwaz

## setAIStatic

**Description:**
Sets AI to not move from the spot. Essentially disabling "PATH", but also works with lambs.

**Parameters:**
- ai: OBJECT - the AI unit
- isStatic: BOOLEAN - if AI should be static (not moving)

**Returns:**
nothing

**Examples:**

1. 
```
[this,true] call twz_common_fnc_setAIStatic
```

**Author:** Tiwaz

## disableVoice

**Description:**
Disables player voices.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
playerDisableVoice = 1; - in description.ext enables this feature
```

**Author:** Tiwaz

## harderToSpot

**Description:**
Makes players harder to spot via unit traits.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
playerHarderToSpot = 1; - in description.ext enables this feature
```

**Author:** Tiwaz

## persistentInsignia

**Description:**
Ensures insignia stays the same after respawn, only for players

**Parameters:**
- None

**Returns:**
Nothing

**Examples:**

1. 
```
persistentInsignia = 1; in description.ext to enable
```

**Author:** Tiwaz

## serverViewDistance

**Description:**
Sets the servers viewdistance, which also acts as the limit for all clients viewdistance.
	Increasing the server viewdistance impacts AI calculations on the server. Be sensible with it.

**Returns:**
TODO

**Examples:**

1. 
```
serverViewDistance = 1000; in description.ext to set viewDistance to 1000 meters
```

**Author:** Tiwaz

## weaponOnBack

**Description:**
Automaticaly lowers player weapon on respawn.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
playerWeaponOnBack = 1; - in description.ext to enable
```

**Author:** Tiwaz

## zeusRespawnNotification

**Description:**
System for showing notifications to zeus whenever players respawn.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
In description.ext:
	zeusRespawnNotificationDuration = 15; - how long respawned player notification is shown
	zeusRespawnNotification = 1; - enables this system
```

**Author:** Tiwaz

## applyLoadouts

**Description:**
Applies loadouts to units. Made for use with player loadouts, but could be used elswhere as well.

**Parameters:**
- unitClasses: ARRAY of strings - unit classes that should have the loadouts applied
- loadoutData: ARRAY of loadout data:
- - loadouts: ARRAY of loadouts - Unit Loadout Array or config - array in format of https://community.bistudio.com/wiki/Unit_Loadout_Array
- - init: CODE - code to be run local to the unit on init

**Returns:**
nothing

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## createBoxSpawner

**Description:**
Creates a box spawner

**Parameters:**
- spawner: OBJECT - the object with actions on it to spawn boxes
- boxData: ARRAY - array in following format:
- - type: STRING - classname of the box object
- - displayname: STRING - name shown in action menu
- - weapons: ARRRAY of STRINGS - weapon classnames
- - magazines: ARRRAY of STRINGS - magazine classnames
- - backpack: ARRRAY of STRINGS - backpack classnames
- - items: ARRRAY of STRINGS - item classnames

**Returns:**
Nothing

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## createLoadoutSelector

**Description:**
Creates a loadout selector

**Parameters:**
- spawner: OBJECT - object with action for loadout selection
- loadoutData: ARRAY of loadout data:
- - loadouts: ARRAY of loadouts - Unit Loadout Array or config - array in format of https://community.bistudio.com/wiki/Unit_Loadout_Array
- - init: CODE - code to be run local to the unit on init
- - name: STRING - name of the loadout which is shown in action name

**Returns:**
Nothing

**Examples:**

1. 
```

```

**Author:** Tiwaz

## moduleBox

**Description:**
Called by box module

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleBoxSpawner

**Description:**
Called by box spawner module

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleLoadout

**Description:**
Called by box loadout module

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleLoadoutSelection

**Description:**
Called by loadout selection module

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleOverwriteLoadout

**Description:**
Called by overwrite loadout module

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## createTeleporter

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## getArea

**Description:**
Gets area values from a module

**Parameters:**
- module: OBJECT with area - the module

**Returns:**
area: ARRAY format area - [a, b, angle, isRectangle, c]

**Examples:**

1. 
```
_logic call twz_common_fnc_getArea
```

**Author:** Tiwaz

## moduleObjectInit

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleTeleporter

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## groupModuleSpawn

**Description:**
Uses group modules placed in mission to spawn a group.

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## lambs

**Description:**
Returns wether or not lambs is loaded

**Parameters:**
- TODO

**Returns:**
boolean

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleAttack

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleDefend

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleGroups

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleInsertionPoint

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## modulePatrol

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## spawnAllGroups

**Description:**
Used with task modules to spawn all groups

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## moduleRespawn

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## wave

**Description:**
TODO

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

## createServicePoint

**Description:**
Creates a service point for repairing vehicle without player input by entering an area.
	Service point only exists on the clients this function was run on.

**Parameters:**
- center: ARRAY format position OR object - center position of the service point area
- area: ARRAY format AREA - service area
- rearm: BOOLEAN - (optional, default true) rearm?
- repair: BOOLEAN - (optional, default true) repair?
- refuel: BOOLEAN - (optional, default true) refuel?
- ground: BOOLEAN - (optional, default true) Repair ground?
- air: BOOLEAN - (optional, default true) Repair air?

**Returns:**
logic: OBJECT - the logic representing the service point

**Examples:**

1. 
```
servicePoint = [[0,0,0],[10, 10, 0, false, 5]] call twz_vehicleService_fnc_createServicePoint;
```

**Author:** Tiwaz

## moduleServicePoint

**Description:**
Called by module globally

**Parameters:**
- TODO

**Returns:**
TODO

**Examples:**

1. 
```
TODO
```

**Author:** Tiwaz

