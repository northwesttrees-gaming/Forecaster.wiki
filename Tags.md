# 🏷️ About
The contents of this page list the Minecraft tags used in the mod and what they are related to in their uses.

# 🧱 Block Tags
### forecaster:can_grow_from_pollen
- Any blocks in this tag that has a blockstate called age with the value less than 7 will be pollenated from entities.
- Blocks in this tag have a 1 in 400 chance each entity tick to be pollinated.
- Crop target entity must be simulated in order for pollination to happen.
- See forecaster:entities_that_spread_pollen for more information for custom entities.
- Adds support for custom crops to be pollenated.

### forecaster:crops
- Used to determine what blocks should spawn a crop target entity.
- Required for crop advanced crop mechanics.
- The crop target entity de-spawns if a block at it's position is not in this tag.
- The crop target display entity de-spawns if the block at it's position is not in this tag. 

### forecaster:drops_chili_pepper_seeds
- Blocks that drop chili pepper seeds.
- Allows support for testing from other mods.

### forecaster:farmland
- Tag is used for blocks chili peppers can grow on.
- Tag is used for blocks chili peppers can be placed on.

### forecaster:televisions
- Blocks in this tag when right-clicked will open the forecast screen.
- Gives the advancement Weather Channel when you check the forecast.
- Gives the advancement New Furniture when the block is placed.
- Allows support for testing from other mods.

### forecaster:weather_radios
- Gives the advancement Weather Signal when the block is placed.
- Allows support for testing from other mods.

# 📗 Enchantment Tags
### forecaster:enchantments/fortitude
- Any armor in this tag will give immunity to hot and cold status effects.

### forecaster:enchantments/dryness
- Any armor in this tag will give immunity to the soaked status effect.

### forecaster:enchantments/immunity
- Any armor in this tag will give immunity to the sick status effect.

# 🐷 Entity Tags
### forecaster:entities_that_spread_pollen
- Any entity that is in this tag with a entity logic NeoForgeData NBT tag called `HasNectar` of a value of true will have a chance to spread pollen to crops.
- Any entity that is in this tag with entity data `HasNectar` with a 1b value will like bees with pollen will have a chance to spread pollen to crops.
- The entity bust be no higher than 5 blocks above the base of the crop to grow.
- Happy villager particles will spawn at the base of the crop when pollenated.
- Crop age will increase by 1 when pollenated.

# 💎 Item Tags
### forecaster:amethyst_shard
- Contains the tag c:gems/amethyst
- Used in the television recipe.

### forecaster:bowl
- Used in the chicken noodle soup recipe.

### forecaster:chicken_noodle_soup
- Used for mod support.

### forecaster:chili_peper_seeds
- The item that drops when the player breaks grass or ferns.

### forecaster:chili_peppers
- Used in spicy kabob recipes.

### forecaster:cocoa
- Used in the cocoa ice cream recipe.

### forecaster:cocoa_ice_cream
- Used for cross mod support.

### forecaster:cooked_beef_kabob
- Used in the spicy beef kabob recipe.

### forecaster:cooked_chicken
- Used in the chicken noodle soup recipe.

### forecaster:cooked_chicken_kabob
- Used in the spicy chicken kabob recipe.

### forecaster:cooked_mutton_kabob
- Used in the spicy mutton kabob recipe.

### forecaster:cooked_pork_kabob
- Used in the spicy mutton kabob recipe.

### forecaster:copper_ingot
- Contains the tag c:ingots/copper.
- Used in the television recipe.
- Used in the weather radio recipe.

### forecaster:glow_berries
- Used in the glow berry ice cream recipe.

### forecaster:glow_berry_ice_cream
- Used for cross mod support.

### forecaster:planks
- Contains the tag minecraft:planks.
- Used in the television recipe.
- Used in the weather radio recipe.

### forecaster:rain_gear
- Contains armor items that prevent the soaked effect.

### forecaster:raw_beef
- Used in the raw beef kabob recipe.

### forecaster:raw_beef_kabob
- Used in the cooked beef kabob recipe.

### forecaster:raw_chicken
- Used in the raw chicken kabob recipe.

### forecaster:raw_chicken_kabob
- Used in the cooked chicken kabob recipe.

### forecaster:raw_mutton
- Used in the raw mutton kabob recipe.

### forecaster:raw_mutton_kabob
- Used in the cooked mutton kabob recipe.

### forecaster:raw_pork
- Used in the raw pork kabob recipe.

### forecaster:raw_pork_kabob
- Used in the cooked pork kabob recipe.

### forecaster:redstone_dust
- Contains the tag c:dusts/redstone.
- Used in the weather radio recipe.

### forecaster:snowball
- Used in the glow berry ice cream recipe.
- Used in the sweet berry ice cream recipe.
- Used in the cocoa ice cream recipe.

### forecaster:spicy_beef_kabob
- Allows support for testing from other mods.

### forecaster:spicy_chicken_kabob
- Allows support for testing from other mods.

### forecaster:spicy_mutton_kabob
- Allows support for testing from other mods.

### forecaster:spicy_pork_kabob
- Allows support for testing from other mods.

### forecaster:sticks
- Contains the tag c:rods/wooden.
- Used in the television recipe.

### forecaster:sweet_berries
- Used in the sweet berry ice cream recipe.

### forecaster:sweet_berry_ice_cream
- Used for cross mod support.

### forecaster:televisions
- Gives the advancement Television Plus when the item is crafted.
- Allows support for testing from other mods.

### forecaster:weather_radios
- Gives the advancement Weather Radio Waves when the item is crafted.
- Allows support for testing from other mods.

### forecaster:wheat
- Used in the chicken noodle soup recipe.
- Used in the glow berry ice cream recipe.
- Used in the sweet berry ice cream recipe.
- Used in the cocoa ice cream recipe.