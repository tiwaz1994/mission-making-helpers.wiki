# Wave

A new [respawn template]([https://](https://community.bistudio.com/wiki/Arma_3:_Respawn#Respawn_Templates)) called `twz_respawn_wave`. The template lets all dead players respawn every x seconds based on respawn delay. I created this, because the vanilla wave respawn template always had you wait a minimum of the respawn delay, giving you less control over what you want.

Example on how to use it together with other popular respawn templates:

Description.ext:

```c++
respawnTemplates[] = {"ace_spectator","Counter","twz_respawn_wave"};
```

# Respawn Modules

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/d2b0f9b6-10d2-4cbe-a062-0b608874cce2)

The respawn modules are essentially the same as placing a respawn marker, only that you can move these around as zeus during the game to adjust respawn position however you want. Should be used together with [respawn type]([https://](https://community.bistudio.com/wiki/Arma_3:_Respawn#Respawn_Types)) `"BASE"`

Description.ext:

```c++
Respawn = 3;
```

Only one respawn module per type should exist.
