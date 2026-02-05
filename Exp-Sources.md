# Information
Exp Sources are interactions that will grant the player experience in a skill. 

All ExpSources have two fields in common. <br><br>
`expGain`: This is the base amount of exp to give the player for the skill.<br>
`type`: This is what is used to set which type of ExpSource it is. 

## Current Minecraft Sources

* [Block Break](#block-break-exp-source)
* [Block Interaction](#block-interact-exp-source)
* [Consume Food](#consume-food-exp-source)
* [Consume Potion](#consume-potion-exp-source)
* [Craft](#craft-exp-source)
* [Enchant](#enchant-exp-source)
* [Entity Interact](#entity-interact-exp-source)
* [Entity Kill](#entity-kill-exp-source)
* [Item Use](#item-use-exp-source)
* [Potion Brew](#potion-brew-exp-source)
* [Villager Trade](#villager-trade-exp-source)

## Current Cobblemon Sources

* [Capture](#capture-exp-source)
* [Egg Hatch](#egg-hatch-exp-source)
* [Evolution](#evolution-exp-source)
* [Fossil Revive](#fossil-revive-exp-source)
* [Level Up](#level-up-exp-source)
* [NPC Battle](#npc-battle-exp-source)
* [Player Battle](#player-battle-exp-source)
* [Wild Battle](#wild-battle-exp-source)

# Minecraft Exp Sources

## Block Break Exp Source
This skill grants exp when the player breaks a block that matches a target and the properties.

Example:
```json
{
  "expGain": 1,
  "targets": [
    "minecraft:dirt",
    "#minecraft:logs"
  ],
  "requiredProperties": {
    "axis": "y"
  },
  "type": "osmc:block_break"
}
```
* `targets` : A list of valid block ids and block tags
* `requiredProperties` : The [block state properties](https://minecraft.wiki/w/Block_states) the block needs to be valid

## Block Interact Exp Source
Gives the player exp when they interact with certain blocks.

Example:
```json
{
  "expGain": 1,
  "targets": [
    "#cobblemon:apricorns"
  ],
  "requiredProperties": {
    "age": "3"
  },
  "type": "osmc:block_interact"
}
```
* `targets`: A list of valid block ids and block tags
* `requiredProperties` : The [block state properties](https://minecraft.wiki/w/Block_states) the block needs to be valid

## Consume Food Exp Source
Is trigged when the player eats a valid food item.

Example:
```json
{
  "expGain": 1,
  "items": [
    {
      "id": "minecraft:apple",
      "count": 1
    }
  ],
  "type": "osmc:consume_food"
}
```
* `items`: A list of valid items

## Consume Potion Exp Source
Happens when the player drinks the specified potion.

Example:
```json
{
  "expGain": 1,
  "effects": [
    "minecraft:regeneration",
    "minecraft:instant_health",
    "minecraft:speed"
  ],
  "formula": "xp + duration + amplifier",
  "type": "osmc:consume_potion"
}
```
* `effects`: A list of valid potion effects
* `formula`: The formula to calculate the exp this gives. These are valid variables:
> * `duration`: The length of the effect, in ticks
> * `amplifier`: The strength of the effect
> * `xp`: The base exp gain

## Craft Exp Source
Triggered when the player crafts a valid item. 
**They gain the exp for each item crafted, not for each craft. **
**For example, crafting sticks gives you 4 sticks and will trigger this 4 times.**

Example:
```json
{
  "expGain": 1,
  "items": [
    {
      "id": "minecraft:stick",
      "count": 1
    }
  ],
  "type": "osmc:craft"
}
```
* `items`: A list of valid items

## Enchant Exp Source
This happens when the player enchants something with the specified enchants.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp + (level * 2)",
  "targets": [
    "minecraft:mending",
    "#minecraft:exclusive_set/armor"
  ],
  "type": "osmc:enchant"
}
```
* `expFormula`: This is used to calculate how much exp the player gets. It has a couple valid variables:
> * `xp`: The base expGaim
> * `level`: The level of the enchantment
> * `power`: The enchanting power of the table they are using
> * `spent`: The amount of xp levels they used to enchant

## Entity Interact Exp Source
Triggers when the player interacts with a valid entity.

Example:
```json
{
  "expGain": 1,
  "entities": [
    "minecraft:boat"
  ],
  "type": "osmc:entity_interact"
}
```
* `entities`: A list of valid entities

## Entity Kill Exp Source
Fires when the player kills a valid entity.

Example:
```json
{
  "expGain": 1,
  "entities": [
    "minecraft:pig"
  ],
  "type": "osmc:entity_kill"
}
```
* `entities`: A list of valid entities

## Item Use Exp Source
Happens when the player uses an item (right clicks the item).

Example:
```json
{
  "expGain": 1,
  "items": [
    {
      "id": "minecraft:stick",
      "count": 1
    }
  ],
  "type": "osmc:item_use"
}
```
* `items`: A list of valid item stacks

## Potion Brew Exp Source
Happens when the player is brewing potions.

Example:
```json
{
  "expGain": 1,
  "ingredients": [
    {
      "id": "minecraft:nether_wart",
      "count": 1
    }
  ],
  "type": "osmc:potion_brew"
}
```
* `ingredients`: A list of valid items needed to be used as potion ingredients

## Villager Trade Exp Source
This happens when the player trades with villagers.

Example (input items):
```json
{
  "expGain": 1,
  "expFormula": "xp * (2*one + 1*two + 3*three)",
  "inputItems": [
    {
      "id": "minecraft:emerald",
      "count": 1
    }
  ],
  "outputItems": [],
  "type": "osmc:villager_trade"
}
```

Example (output items):
```json
{
  "expGain": 2,
  "expFormula": "xp * (2*one + 1*two + 3*three)",
  "inputItems": [],
  "outputItems": [
    {
      "id": "minecraft:emerald",
      "count": 1
    }
  ],
  "type": "osmc:villager_trade"
}
```
* `expFormula`: The formula used to give the player exp. There are a few valid variables:
> * `xp`: The base expGain
>* `one`: Quantity of the first item in the trade
>* `two`: Quantity of the second item from the trade
>* `three`: Quantity of the received item in the trade
* `inputItems`: A list of valid items for the player to give to the villager
* `outputItems`: A list of valid items for the player to receive from the villager

# Cobblemon Exp Sources

## Capture Exp Source
Happens when the player catches a valid Pokémon species.

Example:
```json
{
  "expGain": 1,
  "expFormula": "(p_level + ball_modifier * (1 + p_shiny)) * (1 + p_legendary)",
  "species": [
    "cobblemon:magikarp"
  ],
  "type": "osmc:cobblemon_capture"
}
```

Example (No species):
```json
{
  "expGain": 1,
  "expFormula": "(p_level + ball_modifier * (1 + p_shiny)) * (1 + p_legendary)",
  "species": [],
  "type": "osmc:cobblemon_capture"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * `ball_modifier`: The catch rate of the ball used
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)
* `species`: A list of valid species. If none is listed, it counts as a default source. Being used if there are no other ExpSources that are valid

## Evolution Exp Source
Happens whenever a player evolves their Pokémon.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp + p_stage",
  "type": "osmc:cobblemon_evolution"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)

## Egg Hatch Exp Source
Happens whenever the player hatches an egg.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp",
  "type": "osmc:cobblemon_egg_hatch"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)

## Level Up Exp Source
Fires when the player levels up a Pokémon.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp * p_level",
  "type": "osmc:cobblemon_level_up"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)

## NPC Battle Exp Source
Fires when the player defeats an NPC.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp * p_level",
  "type": "osmc:cobblemon_npc_battle"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)

## Player Battle Exp Source
Fires when the player defeats another player.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp * p_level",
  "type": "osmc:cobblemon_player_battle"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)

## Wild Battle Exp Source
Fires when the player defeats a wild Pokémon.

Example:
```json
{
  "expGain": 1,
  "expFormula": "xp * p_level",
  "type": "osmc:cobblemon_wild_battle"
}
```
* `expFormula`: The formula used to calculate the exp the player gets. There are various valid variables:
> * [Any Pokémon Variables](https://github.com/Elrol/OSMC/wiki/Pokémon-Variables)