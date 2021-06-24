## Game Engine

This game was made in Unity, a very popular game engine for both 2D and 3D games. We chose this game engine because all members of the developer team had already worked with Unity for the first assignment, and because of the wide array of support material due to it's popularity.

## AI

There were 2 main AIs developed for this game, one used for both the regular and the flying enemy and one for the boss enemy which expanded the base AI.

### Regular AI

In the beginning, the enemies can't see the player, and they are only able to see him if the player is at front (within a 180º angle) at a distance shorter than 50 and without obstacles blocking his line of sight, or if he is attacked by the player, thus enabling the player to do sneak attacks.

When the enemy can see the player, he will approach him until a set distance, and then attack.

If the enemy attacks the player or is attacked by him, he will warn all enemies within a set distance of the location of the player. That way, even if the enemy can't directly see the player due to an obstacle, he will still be able to follow him.
The enemy looses track of the player if the player gets further away than 50.

### Boss AI

Additionally to what is explained in the **Regular AI** section, the Boss Demon's AI also checks if a path to the player is possible. If it is, it'll walk in the direction of the player and do the melee attack when close enough. If a path is not possible, it will do its magic attack, which is a ranged attack that throws a fire ball at the player. The enemy is 100% accurate, but the fire ball is slow enough for the player to easily avoid it, if they're not distracted.

The Boss Demon will also have two randomly triggered states: **taunt** and **stomp**. Both of these states have a cooldown that doesn't allow them to be triggered too many times. The **taunt** state makes the Boss Demon perform a taunt that leaves it vulnerable to the player. The **stomp** state stuns any characters in the stomp's range (player and enemies). It can only be triggered when the player is in the stomp's range.