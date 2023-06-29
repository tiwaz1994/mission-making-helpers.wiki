This page still sucks, i recommend looking at the function headers in function viewer instead. I should write something to export those into markdown format at some point.

# fnc_addACEItems.sqf

Description:
	Add some basic ACE medical items to a unit, values right now hardcoded due to lazyness

# fnc_addDestroyWithFireAction.sqf

Description:
	Adds action to destroy object with fire grenade (AN M14 from ACE)

# fnc_addToCargo.sqf

Description:
	Add any item to cargo

# fnc_distanceToClosestPlayer.sqf

Description:
	Returns distance to closest player from position

# fnc_endMissionWithOutro.sqf

Description:
	Plays an outro video and then ends the mission

# fnc_forceFace.sqf

Description:
	Forces certain face on playable unit. Persists through respawn.

# fnc_getPosWithinConstraints.sqf

Description:
	Gets a position with direction between dirFrom and dirTo, 
	at least distance away from pos and at least center away from nearest player 

# fnc_nearPlayer.sqf

Description:
    Check whether these are any players within a certain distance of a unit.

# fnc_quickTravel.sqf

Description:
	Teleports a group of players with a transition.

# fnc_quickTravelClient.sqf

Description:
	Teleports local client with fancy transition
	Fades out, shows text and teleports the player before fading back in again.

# fnc_randomSpreadPosInArea.sqf

Description:
	Gets somewhat evenly distributet random positions in an area

# fnc_saveTeleportGroup.sqf

Description:
	Teleports a group safely (attempting to avoid spawning them inside objects)

# fnc_setAIStatic.sqf

Description:
	Sets AI to not move from the spot. Essentially disabling "PATH", but also works with lambs.