## Akira

**Akira** is a skilled demon slayer swordsman who dedicated his whole life to ridding the world of hell beasts.

This is the character that the player controls.

He can walk and run (input should be analog), jump and dodge roll.

He can use ziplines placed in the environment and hang from certain ledges.

He has regenerative health and stamina that he can improve with health and energy upgrades.

All the special abilities have to be unlocked before they can be used. Each ability consumes a specific amount of energy, which also limits its use.

#### Attacks
* **Punch (without sword)** - Simple punch that damages opponent when contact is made
* **High Kick (without sword)** - Kick that damages opponent when contact is made; this has to be performed right after the punch, it cannot be done isolated
* **Simple Slash (with sword)** - Single slice with sword that damages opponent when contact is made
* **Slash Combo (with sword)** - Succession of 2 sword slices and a final stronger downward slice; this has to be performed right after the simple slash, it cannot be done isolated


#### Special Abilities
* **Fire Wall** - Using the sword, form a fire wall that damages opponents that touch it
* **Leap** - Jump further than normally and land, forming a surface of fire that damages opponents standing on it
* **Fire Breath** - Spit fire from your mouth and continuously damage enemies standing in front of it

#### States
* Movement
* Attack (with or without sword)
* Hit Reaction
* Dodge roll
* Jump
* Hang
* Climb
* Fall
* Swing Zipline
* Leap
* Fire Wall
* Breathe Fire
* Death

![Akira State Machine 1](./resources/AkiraStateMachine1.png)
![Akira State Machine 2](./resources/AkiraStateMachine2.png)

#### Concept Art

![Akira Concept Art](https://i.postimg.cc/1RLmfsfk/Akira-Final.jpg)

#### Assets

* [3D Model](https://github.com/Octanas/Hellish/wiki/Models-and-Animations#akira)
* [Sounds](https://github.com/Octanas/Hellish/wiki/Sound)

## Enemies
### Fire Demon

The **Fire Demon** is a simple humanoid demon that attacks the player by throwing fireballs. It should chase the player until he's at throwing range.

#### Attacks
* **Fire Ball** - Attack from distance with fire balls

#### States
* Movement
* Attack
* Hit Reaction
* Death

![Fire Demon State Machine](./resources/FireDemonStateMachine.png)

#### Concept Art

![Fire Demon Concept Art](https://i.postimg.cc/HW0Z7txT/referencia-1rrrr.jpg)

#### Assets

* **[3D Model](https://github.com/Octanas/Hellish/wiki/Models-and-Animations#fire-demon)**
* **[Sounds](https://github.com/Octanas/Hellish/wiki/Sound)**

### Flying Demon

The **Flying Demon** is a humanoid demon that has wings and flies. It hovers at a small distance from the ground and attacks the player by making a lunge attack when close to him.

#### Attacks
* **Lunge** - Move quickly towards the player, with a slow recovery back to idle state

#### States
* Movement
* Attack
* Hit Reaction
* Death

![Flying Demon State Machine](./resources/FlyingDemonStateMachine.png)

#### Concept Art

![Flying Demon Concept Art](https://i.postimg.cc/WbhZP2xx/female-demon-final.jpg)

#### Assets

* **[3D Model](https://github.com/Octanas/Hellish/wiki/Models-and-Animations#purple-demon)**
* **[Sounds](https://github.com/Octanas/Hellish/wiki/Sound)**

### Gurēto Oni (Boss Demon)

**Gurēto Oni** is the great demon that once tried to transform Akira into a demon.

He is much bigger than all the other characters so he should feel heavier.

He should randomly do a taunt animation, during which the player will have the chance to hit him more easily.

His melee attack and stomp states should be uninterruptable. To show damage taken during these states, the model should have some kind of indication (change color, highlight, etc).

#### Attacks
* **Melee Attack** - Sequence of 2 sideways strikes with the club, ending with a stronger downwards blow
* **Fire Ball** - When the player is too far away to strike, throw a fireball at him
* **Stomp** - Strong stomp on the ground that does not damage but stuns any character that's in the attack's range (player or other enemies)

#### States
* Idle
* Moving
* Attack (uninterruptable)
* Magic Attack
* Stomp (uninterruptable)
* Taunt
* Hit Reaction
* Death

![Boss Demon State Machine](./resources/BossDemonStateMachine.png)

#### Concept Art

![Gurēto Oni Concept Art](https://i.postimg.cc/wMSjzdmd/boss.jpg)

#### Assets

* **[3D Model](https://github.com/Octanas/Hellish/wiki/Models-and-Animations#boss-final)**
* **[Sounds](https://github.com/Octanas/Hellish/wiki/Sound)**