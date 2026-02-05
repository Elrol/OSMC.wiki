## Information
Skill Effects are passive bonuses that do various things based on your skill level.

All SkillEffects have three fields in common. <br><br>
`reqLevel`: This is the required level the player must have in the skill before it will take effect.<br>
`expGainFormula": This is the formula that is used to give the player exp for the skill when the effect happens.<br>
`type`: This is what is used to determine the type of SkillEffect it is.

### Current Passive Skill Effects

* [Block Drop Multiplier](#block-drop-multiplier-skill-effect)

## Block Drop Multiplier Skill Effect
This effect happens when the player breaks a block and it affects the amount of items dropped.

Example:
```json
{
  "chanceFormula": "1",
  "targets": [
    "minecraft:cobblestone",
    "minecraft:diorite",
    "minecraft:andesite",
    "minecraft:granite",
    "minecraft:sandstone"
  ],
  "blocks": [
    "#c:stones",
    "#c:sandstone/blocks"
  ],
  "reqLevel": 1,
  "expGainFormula": "extra",
  "type": "osmc:block_drop_multiplier"
}
```