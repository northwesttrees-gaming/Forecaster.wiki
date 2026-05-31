# About The Effect
This [status effect](https://github.com/northwesttrees-gaming/Forecaster/wiki/Status-Effects) happens during cold snap events.
During a cold snaps the player may become cold which temporarily edits the players attributes.
If not treated the player can become sick.

### Active Attributes
Below are the attribute values added to the player when they get this effect.

1. `(-0.01)` Movement speed.
2. `(-0.01)` Sneaking speed.
3. `(-0.01)` Attack speed.
4. `(-0.01)` Block break speed.
5. `(-0.01)` Submerged mining speed.

### Conditions
There are several conditions that must happen for the player to become cold.

1. The game is not peaceful.
2. The player is not in creative.
3. The player is not sick.
4. The player is not in a sealed room.
5. The current event is a cold snap.
6. The player is not already cold.
7. The player is does not have the [cold cure effect](https://github.com/northwesttrees-gaming/Forecaster/wiki/Cold-Cure-Effect).
8. The player is not wearing a full set of armor that is tagged with the `forecaster:cold_gear` tag.

### Getting The Effect
If all the conditions are met the the player will become cold.
This will apply a level 1 status effect to the player for a duration based on the difficulty.

- Peaceful: Effect won't happen.
- Easy: 10 minutes
- Normal: 5 minutes
- Hard: 1 minute

### Preventatives
Players can avoid getting cold by doing one of the following things.
1. Staying in a sealed room no larger than 32x32x32 blocks with a maximum of 32768 of air blocks.
2. Eat hot foods such as spicy kabobs this will give the [cold cure effect](https://github.com/northwesttrees-gaming/Forecaster/wiki/Cold-Cure-Effect).
3. Wear a full set of cold gear armor which can prevent you from getting cold.
4. Have at least one armor piece with the fortitude enchantment on it.

### When It Expires
If the player does not take preventative measures of becoming sick they will get the sick level 1 effect

1. The difficulty is not peaceful.
2. The player must not be in creative.
3. The player must not have the sick cure effect.
4. The player must not have any armor piece with immunity enchantment on it.

The duration of becoming sick depends on the difficulty.

- Peaceful: Effect won't happen.
- Easy: 10 minutes
- Normal: 5 minutes
- Hard: 1 minute