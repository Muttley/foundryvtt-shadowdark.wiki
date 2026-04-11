System Version 4.0.0
# Actor Data
## Player Data Model
### Schema Fields

`system.abilities.<str|dex|con|int|wis|cha>.value`: *int*

`system.ancestry`: *uuid*

`system.alignment`: *string* <"lawful", "neutral", "chaotic">

`system.attributes.ac.value`: *int* 

`system.attributes.ac.<this|armor_base_type|name_of_property|unarmored>`: *int*

`system.attributes.hp.max`: *int*

`system.attributes.hp.value`: *int*

`system.background`: *uuid*

`system.class`: *uuid*

`system.coins.<gp|sp|cp>`: *int*

`system.deity`: *uuid*

`system.languages`: *Array < uuid >*

`system.level.value`: *int*

`system.level.xp`: *int*

`system.luck.available`: *int*

`system.luck.remaining`: *int*

`system.patron`: *uuid*

`system.renown`: *int*

`system.slots`: *int*

`system.spellcastingClasses` : *Array < String >*

### Dynamically Generated Values

`system.abilities.<str|dex|con|int|wis|cha>.mod`: *int*

`system.slotUsage.<coins|gear|gems|treasure|total>` *int*


## NPC Data Model

`system.abilities.<str|dex|con|int|wis|cha>.mod`: *int*

`system.abilities.<str|dex|con|int|wis|cha>.value`: *int*

`system.attributes.hp.max`: *int*

`system.attributes.hp.value`: *int*

`system.attributes.ac.value`: *int*



## Active Effects
Active Effects may target any data model keys. Formulas can be used but they must be deterministic and resolve to an integer number. ie __@level.value + 1__


# Rolling

`shadowdark.dice.rollFromConfig(rollConfig)`

```
rollConfig {
	actor: actorDocument
	attack: {
		type: string < melee | ranged > // Options: "melee", "ranged". Default: "melee"
		range: string < close | near | far >
		handedness: string <1H | 2H > 
		ammunitionType: string //Name of the ammunition type to consume.
		criticalMuliplier: int
	},
	cast: {
		focus: bool
		range: string < close | near | far >
		durations: 
		
	}
	damageRoll: rollOptions
        features: string []
	flavorText: string
	item: itemDocument
	mainFormGroups: formGroup []
	mainRoll: rollOptions
	optionalFormGroups: formGroup []
	rollingMode: string < publicroll | gmroll | blindroll | selfroll >
	skipPrompt: bool
	target: tokenDocument
	title: string
}
```
```
rollOptions {
	advantage: int < 0 (normal) | 1 (advantage) | -1 (disadvantage) >
	advantageTooltips: string
	base: string
	bonus: string
	criticalSuccessAt: int
	criticalFailureAt: int
	dc: int
	formula: string
	label: string
	type: string
	tooltips: string
}
```

## Roll Active Effects Keys
Active effects can be used to modify the properties of rolls. The last part of the key modifies whether the modifier will apply to all rolls, using items with a specific name or property, or only when using the item that has the effect (this). *String* type keys can contain full roll formulas, but *Int* types can only use deterministic formulas. 

### Spells

`system.roll.spell.advantage.<all|name_of_spell>` _int_ < 1 or -1 >

`system.roll.spell.bonus.<all|name_of_spell>` _string_ 

`system.roll.spell.damage.<all|name_of_spell>` _string_

### Attacks

`system.roll.<attack|melee|ranged>.advantage.<all|this|weapon_type|name_of_property>` _int_ < 1 or -1 >

`system.roll.<attack|melee|ranged>.bonus.<all|this|weapon_type|name_of_property>` _string_

`system.roll.<attack|melee|ranged>.damage.<all|this|weapon_type|name_of_property>` _string_

`system.roll.<attack|melee|ranged>.extra-damage-die.<all|this|weapon_type|name_of_property>` _int_

`system.roll.<attack|melee|ranged>.upgrade-damage-die.<all|this|weapon_type|name_of_property>` _int_ < 4 to -4 >

`system.roll.<attack|melee|ranged>.critical-multiplier.<all|this|weapon_type|name_of_property>` _int_

`system.roll.<attack|melee|ranged>.critical-threshold.<all|this|weapon_type|name_of_property>` _int_ 

`system.roll.<attack|melee|ranged>.failure-threshold.<all|this|weapon_type|name_of_property>` _int_ 



### Class Abilities

`system.roll.ability.advantage.<all|name_of_ability>` _int_ < 1 or -1 >

`system.roll.ability.bonus.<all|name_of_ability>` _string_ <rollFormula>

`system.roll.ability.damage.<all|name_of_ability>` _string_ <rollFormula>

### Class Talents

`system.bonus.backstabdice` _int_

### HP

`system.roll.hp.advantage` _int_ < 1 or -1 >

`system.roll.hp.bonus` _string_

### Initiative

`system.roll.initiative.advantage` _int_ < 1 or -1 >

`system.roll.initiative.bonus` _string_

### Stats

`system.roll.stat.advantage.<all|str|dex|con|int|wis|cha>` _int_ < 1 or -1 >

`system.roll.stat.bonus.<all|str|dex|con|int|wis|cha>` _int_


# Hooks

### `SD-Roll-Dialog`

Fires while the roll dialog is being prepared, before it renders. Can be used to modify dialog options such as situational effects, ammunition choices, and roll mode.

**Cancellable:** No

| Argument | Type | Description |
|---|---|---|
| `context` | Object | The prepared render context for the roll dialog |

---

### `SD-Stat-Check`

Fires after the roll dialog is confirmed, before an ability check is rolled. Applies to both PCs and NPCs.

**Cancellable:** Yes — returning `false` aborts the roll

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |

---

### `SD-Player-Attack`

Fires after the roll dialog is confirmed, before an attack roll is made.

**Cancellable:** Yes — returning `false` aborts the roll

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |

---

### `SD-Player-Spell`

Fires after the roll dialog is confirmed, before a player casts a spell.

**Cancellable:** Yes — returning `false` aborts the roll

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |

---

### `SD-NPC-Attack`

Fires after the roll dialog is confirmed, before an attack roll is made.

**Cancellable:** Yes — returning `false` aborts the roll

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |

---

### `SD-NPC-Spell-Cast`

Fires after the roll dialog is confirmed, before an NPC casts a spell.

**Cancellable:** Yes — returning `false` aborts the roll

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |

---

### `SD-Player-classAbility`

Fires after the roll dialog is confirmed, before a class ability is used.

**Cancellable:** Yes — returning `false` aborts the action

| Argument | Type | Description |
|---|---|---|
| `config` | Object | The roll config object |
