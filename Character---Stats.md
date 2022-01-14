### Contents
* [Movement](#movement-)
  * [Speed](#speed)
* [Health](#health-)
* [Stamina](#stamina-)
  * [Consumption](#consumption)

---
# Character - Stats

The player has some capabilities that allow him to do actions, move around the game, and give it some "humanity".

# Movement ![Implemented][implemented-badge]
The player is allowed to walk around using the standard movement keys <kbd>WASD</kbd>. It's also able to jump with <kbd>Space</kbd>, sprint with <kbd>Shift</kbd>, and crouch with <kbd>Left-Control</kbd>.

## Speed
The player walks around at a speed of 600 units per second (ups). When sprinting, this value goes up to 1000ups.

# Health ![Partially Implemented][partially-badge]
The player has a maximum health of 200 points. If it goes to 0 or lower, it will be dead.

The [[environment|environment]], or other [[creatures|creatures]] can harm the player and reduce its health.

There are [[items|items]] that helps the player recover its health back to a normal value. Otherwise, health will recover automatically once the player is in a [[comfortable|comfort]] state.

# Stamina ![Partially Implemented][partially-badge]
Actions made by the player consume stamina. It's a bar that will have a value between 0 and 100, and determines how exhausted the player is.

If the stamina goes to 0, the player won't be able to run to sprint until it recovers again. It will be able to jump after it goes up to 10, and to sprint once it goes up to 15.

Stamina can be boosted to levels greater than a 100 with [[adrenaline|items-adrenaline]]. But if it goes over 200, the player will instantly die.

## Consumption
Actions consume stamina, here are the consumption rates:

| Action | Consumption | Recover time | ERR |
|--------|-------------|--------------|-----|
| Sprint | 3.33pps     | 2s           | 15s |
| Jump   | 5ppa        | 2s           | 10s |

*pps*: Stamina Points Per Second (how much stamina is consumed per second).  
*ppa*: Stamina Points Per Action (how much stamina is consumed for each action).  
*ERR*: Stamina Exhaustion Recover Rate (how many stamina points are required to do this action again after reaching 0 stamina).

Stamina is recovered automatically after the Recover Time passes at a rate of 10 points per second.

[implemented-badge]: https://img.shields.io/badge/Status-Implemented-success?style=flat-square
[partially-badge]: https://img.shields.io/badge/Status-Partial-important?style=flat-square
[todo-badge]: https://img.shields.io/badge/Status-TODO-critical?style=flat-square