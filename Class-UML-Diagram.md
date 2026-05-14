![alt](https://github.com/NMSU-CS-CS371/team-project-real-roblox-tower-defense-simulator/blob/main/UML%20Diagram.png)
[UML class tower defense 2- Page 2.pdf](https://github.com/user-attachments/files/26580148/UML.class.tower.defense.2-.Page.2.pdf)


This UML diagram covers the scripts used for game features and their behaviors. The most important classes for this project are the scripts for the base, the mobs, and the towers.

The base class covers the mechanics for the base that the player is required to defend for the game's duration. Its attributes, health and damage, keep track of the base's current health and removes health when the mobs make it to the base.

The mob class covers the mechanics for the enemies the player has to defend the base from. The model attribute associates a visual model to a specific mob type. The max health and current health attributes keep track of the mob's health and removes health when the defending towers damage the mob.

The tower class covers the mechanics for the defending towers the player will use in order to damage and defend against the enemy mobs in order to defend their base. The tower class currently only has the model attribute associating a visual model to specific towers. In the future, the class will include attributes for tower damage, tower range, and tower delay in order to adjust how the towers affect the game play.

The animation class covers the animations of the towers and mobs, and controls when they perform these animations. For example, the attribute "animateTowerEvent : RemoteEvent" tracks when the towers perform their attack animations and their idle animations.