## Information
Exp Sources are interactions that will grant the player experience in a skill. 

All ExpSources have two fields in common. <br><br>
`expGain`: This is the base amount of exp to give the player for the skill.<br>
`type`: This is what is used to set which type of ExpSource it is. 

### Current Minecraft Sources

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

### Current Cobblemon Sources

* [Capture](#capture-exp-source)
* [Egg Hatch](#egg-hatch-exp-source)
* [Evolution](#evolution-exp-source)
* [Fossil Revive](#fossil-revive-exp-source)
* [Level Up](#level-up-exp-source)
* [NPC Battle](#npc-battle-exp-source)
* [Player Battle](#player-battle-exp-source)
* [Wild Battle](#wild-battle-exp-source)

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
Gives the player exp when they interact with certain blocks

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
Is trigged when the player eats a valid food item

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
Happens when the player drinks the specified potion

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