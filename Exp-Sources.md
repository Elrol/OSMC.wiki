## Information
Exp Sources are interactions that will grant the player experience in a skill. 

All ExpSources have two fields in common. <br><br>
`expGain`: This is the base amount of exp to give the player for the skill.<br>
`type`: This is what is used to set which type of ExpSource it is. 

### Current Minecraft Sources

* [Block Break](#block-break-exp-source)
* Block Interaction
* Consume Food
* Consume Potion
* Craft
* Enchant
* Entity Interaction
* Entity Kill
* Item Use
* Potion Brew
* Villager Trade

### Current Cobblemon Sources

* Capture
* Egg Hatch
* Evolution
* Fossil Revive
* Level Up
* NPC Battle
* Player Battle
* Wild Battle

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