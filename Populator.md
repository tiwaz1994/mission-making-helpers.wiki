Simple dynamic generation of units from 3den. Designed to be used with LAMBS Danger. However it will fallback to using CBA AI tasks instead of lambs ones or just simple waypoints. So it can be used without lambs as well, it just won't be as good.

The modules attributes are explained in tooltips and the module description, i won't repeat that here. Just ask me directly if something is unclear.

# Groups

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/6d783970-a2b0-47cd-b189-4b9aa0e37ee3)

Used to define the different group compositions that will be spawned by the other populator modules. Select a side in the modules attributes and then sync one or more groups to it. When populator moduels of the same side spawn a group of that type, it will select randomly from all the synced groups.

# Attack

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/a59ac0be-b297-49a3-a98b-c7d1b552ef02)

The module area sets the area the attack waypoints/tasks are created in. Larger area means the enemies spread out more once reaching the area.

Spawns an attack

# Defend

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/b16730c0-b34a-4c83-a3e0-8ccf0b870ec6)

Creates defending units, some of which will take positions in buildings. Groups are evenly spread out in the modules area.

# Insertion Point

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/25173623-765c-4693-9a45-5894c32a5494)

Regularly spawns groups up to the set amount while spawn condition is met. Will stop entirely once stop conditon is met.

# Patrol

![image](https://github.com/tiwaz1994/mission-making-helpers/assets/22172917/ea236fbe-f0d4-49b9-a36d-d5cc7f6361a9)

Random patrols spawned in area that then patrol within the set range.