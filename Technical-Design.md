## Game Engine
This game was made in Unity, a very popular game engine for both 2D and 3D games. We chose this game engine because all members of the developer team had already worked with Unity for the first assignment, and because of the wide array of support material due to it's popularity.

# AI
There were 2 main AIs developed for this game, one used for both the regular and the flying enemy and one for the boss enemy which expanded the base AI.
## Regular AI
In the beginning, the enemies can't see the player, and they are only able to see him if the player is at front (within a 180º angle) at a distance shorter than 50 and without obstacles blocking his line of sight, or if he is attacked by the player, thus enabling the player to do sneak attacks.
When the enemy can see the player, he will approach him until a set distance, and then attack.
If the enemy attacks the player or is attacked by him, he will warn all enemies within a set distance of the location of the player. That way, even if the enemy can't directly see the player due to an obstacle, he will still be able to follow him.
The enemy looses track of the player if the player gets further away than 50.
## Boss AI
