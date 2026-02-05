Skills in this mod are mainly just collections of ExpSources. 

Example:
```json
{
  "color": "#FF55FF",
  "levelFormula": "floor(level + 300 * 2^(level/7)) / 4",
  "expSources": [],
  "skillEffects": [],
  "globalChanceDrops": {
    "minecraft:string": 0.1
  },
  "enabled": true,
  "id": "osmc:example_skill",
  "displayName": {
    "text": "SKILL NAME HERE",
    "italic": true,
    "bold": true
  }
}
```

`color`: The color of the skill, uses hexadecimal<br>
`levelFormula`: The formula to determine how much experience is needed for each level<br>
`expSources`: The list of [ExpSources](https://github.com/Elrol/OSMC/wiki/Exp-Sources)<br>
`skillEffects`: The list of [SkillEffects](https://github.com/Elrol/OSMC/wiki/Skill-Effects)<br>
`globalChanceDrops`: A map of item ids and the chance of them dropping when gaining any exp for the skill<br>
`enabled`: Allows the skill to be loaded<br>
`displayName`: The name of the skill