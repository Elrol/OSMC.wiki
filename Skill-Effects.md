## Information
Skill Effects are passive bonuses that do various things based on your skill level.

All SkillEffects have three fields in common. <br><br>
`reqLevel`: This is the required level the player must have in the skill before it will take effect.<br>
`expGainFormula`: This is the formula that is used to give the player exp for the skill when the effect happens.<br>
`type`: This is what is used to determine the type of SkillEffect it is.

### Current Passive Skill Effects

* [Block Drop Multiplier](#block-drop-multiplier-skill-effect)

## Block Drop Multiplier Skill Effect
This effect happens when the player breaks a block and it affects the amount of items dropped.

Example:
```json
{
  "chanceFormula": "(level * count) + 1",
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
  "expGainFormula": "level * extra",
  "type": "osmc:block_drop_multiplier"
}
```
Here are the unique settings:
* `chanceFormula`: This is what is used to determine how many extra items should be dropped. It currently has two variables it can use. They are:
> * `level`: This is the skill level
> * `count`: This is how many of this item were initially dropped
* `targets`: A list of items and item tags to apply this to
* `blocks`: A list of blocks and block tags that are valid sources of these drops