System Version 4.0.0

## Actor Data
### Player Data Model
| Schema Field | Type |
|--------------|------|
| `system.abilities.<str\|dex\|con\|int\|wis\|cha>.value` | int |
| `system.alignment` | string <"lawful", "neutral", "chaotic"> |
| `system.attributes.ac.value` | int |
| `system.attributes.ac.<this\|armor_base_type\|name_of_property\|unarmored>` | int |
| `system.attributes.hp.max` | int |
| `system.attributes.hp.value` | int |
| `system.coins.<gp\|sp\|cp>` | int |
| `system.languages` | Array < uuid > |
| `system.level.value` | int |
| `system.level.xp` | int |
| `system.luck.available` | int |
| `system.luck.remaining` | int |
| `system.renown` | int |
| `system.slots` | int |
| `system.spellcasting.classes` | Array < String > |

### Read Only Values

| Schema Field | Type |
|--------------|------|
| `system.abilities.<str\|dex\|con\|int\|wis\|cha>.mod` | int |
| `system.ancestry` | uuid |
| `system.background` | uuid |
| `system.class` | uuid |
| `system.deity` | uuid |
| `system.patron` | uuid |
| `system.slotUsage.<coins\|gear\|gems\|treasure\|total>` | int |