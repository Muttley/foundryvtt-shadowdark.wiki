
# Active Effects
## Bonuses
Formulas can be used as bonuses values but must be deterministic, and resolve to a single integer number.
`system.bonus.ac` int
`system.bonus.slots` int
`system.bonus.hp` int
`system.bonus.str` int
`system.bonus.str` int
`system.bonus.str` int
`system.bonus.str` int

## Rolling
### Spells

`system.roll.spell.advantage.<all|name_of_spell>` _int_ <1|-1>

`system.roll.spell.bonus.<all|name_of_spell>` _string_ <rollFormula>

`system.roll.spell.damage.<all|name_of_spell>` _string_ <rollFormula>

### Attacks

`system.roll.<melee|ranged>.advantage.<all|this|weapon_type|name_of_property>` _int_ < 1 | -1 >

`system.roll.<melee|ranged>.bonus.<all|this|weapon_type|name_of_property>` _string_ <rollFormula>

`system.roll.<melee|ranged>.damage.<all|this|weapon_type|name_of_property>` _string_ <rollFormula>

`system.roll.<melee|ranged>.extra-damage-die.<all|this|weapon_type|name_of_property>` _string_ <rollFormula>

`system.roll.<melee|ranged>.upgrade-damage-die.<all|this|weapon_type|name_of_property>` _int_ < 1 | -1 >

`system.roll.<melee|ranged>.success-threshold.<all|this|weapon_type|name_of_property>` _int_

`system.roll.<melee|ranged>.failure-threshold.<all|this|weapon_type|name_of_property>` _int_

`system.roll.<melee|ranged>.critical-multiplier.<all|this|weapon_type|name_of_property>` _int_

### Abilities

`system.roll.ability.advantage.<all|name_of_ability>` _int_ < 1 | -1 >

`system.roll.ability.bonus.<all|name_of_ability>` _string_ <rollFormula>

`system.roll.ability.damage.<all|name_of_ability>` _string_ <rollFormula>

### HP

`system.roll.hp.advantage` _int_ < 1 | -1 >

`system.roll.hp.bonus` _string_

## Roll Data
# Hooks