Skills in this mod are mainly just collections of ExpSources. 

Example:
```json
{
  "color": "#FF55FF",
  "levelFormula": "floor(level + 300 * 2^(level/7)) / 4",
  "expSources": [],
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

`color`: The color of the skill, uses hexadecimal
`levelFormula`: The formula to determine how much experience is needed for each level
`expSources`: The list of [ExpSources](https://github.com/Elrol/OSMC/wiki/Exp-Sources)
`globalChanceDrops`: A map of item ids and the chance of them dropping when gaining any exp for the skill
`enabled`: Allows the skill to be loaded
`displayName`: The name of the skill