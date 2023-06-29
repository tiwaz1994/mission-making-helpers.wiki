Some extra features in this mod can only be toggled on in the [description.ext](https://community.bistudio.com/wiki/Description.ext). This page contains all of those.

# Disable Voice

Disables player voice

```c++
playerDisableVoice = 1;
```

# Harder to spot players

Makes players harder to spot by AI. Recommended for maps with a lot of vegetation.

```c++
playerHarderToSpot = 1;
```

# Persistent Insignia

Ensures insignias stay on players after respawn

```c++
persistentInsignia = 1;
```

# Server view distance

Sets the servers viewdistance, which also acts as the limit for all clients (players) viewdistance.
Increasing the server viewdistance impacts AI calculations on the server. Be sensible with it.

```c++
serverViewDistance = 1000;
```

# Lower player weapon on respawn

Automaticaly lowers player weapon on respawn.

```c++
playerWeaponOnBack = 1;
```

# Zeus respawn notifications

Notifies zeus of players respawning. Shows the names in a list. Names will stay in the list for a few seconds before dissapearing based on zeusRespawnNotificationDuration .

```c++
zeusRespawnNotificationDuration = 15;
zeusRespawnNotification = 1;
```
