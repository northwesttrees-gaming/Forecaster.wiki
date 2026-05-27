# Soaked
### Description
The player will get soaked when out side in the rain or thunder.  
There are a few conditions in order for this effect to happen.

### Active Attributes
1. `(-0.01)` Movement speed.
2. `(-0.01)` Sneaking speed.

### Conditions
1. The game difficulty not be peaceful.
2. The player is not in creative.
3. The player is not already sick.
4. The world is raining (it can also rain during thundering).
5. The player is not soaked already.
6. The player does not have a [soaked cure effect](https://github.com/northwesttrees-gaming/Forecaster/wiki/Soaked-Cure-Effect).
7. There is not a block above the player.
8. The player can see the sky.
9. The player is not wearing a full set of armor that is tagged with the "forecaster:rain_gear" tag.

### Getting The Effect
If these conditions are all met, the player will become soaked.
If the world is thundering the player will get a level 2 soaked effect.
If it's only raining then the player will get a level 1 soaked effect.

Depending on the difficulty will depend on how long the player will have until the effect will run out.
- Peaceful: Effect won't happen.
- Easy: 10 minutes
- Normal: 5 minutes
- Hard: 1 minute

### Preventatives
There are a few things the player can do to avoid getting soaked.

1. Have the [soaked cure effect](https://github.com/northwesttrees-gaming/Forecaster/wiki/Soaked-Cure-Effect), this is obtained from the Potion of Dryness, when the player already has the soaked effect.
2. Stay under blocks such as in caves, or structures until the rain/thunder has passed.
3. Wear a full set of rain gear as armor this will prevent you from getting soaked.

### When It Expires
If the player does not cure the effect before the soaked effect expires the player will get sick. But there is a catch.

1. The difficulty is not peaceful.
2. The player must not be in creative.
3. The player must not have the soaked cure effect.
4. The player must not have the sick cure effect.
  
If these conditions are met then the player will get sick based if the weather is thundering or just raining.

- If the weather is thundering then the player will get a level 2 effect of sickness.
- If the weather is just raining then the player will get a level 1 effect of sickness.

Depending on the game difficulty the player will have a specific duration of time to deal with the sickness effect.
- Peaceful: Effect won't happen.
- Easy: 10 minutes
- Normal: 5 minutes
- Hard: 1 minute