## Why isn't the Spells tab isn't showing on my player sheet?
Make sure you're on v4.0.3 of the system. Then try re-adding the relevant spellcasting Talent from the Compendium:

<img width="523" height="373" alt="drag-talent" src="https://github.com/user-attachments/assets/d8867c6c-727b-4dfc-9d9a-be2e0e322b75" />

Alternatively, you can enter the key/value pair into the Active Effect manually. A list of acceptable values can be found on the [[Active Effects|https://github.com/Muttley/foundryvtt-shadowdark/wiki/Active-Effects#character-keys]] page.

<img width="548" height="251" alt="spell-class" src="https://github.com/user-attachments/assets/52fce467-decb-4607-813b-770a451b6987" />

## What is a UUID? Where do I find it?

A UUID (Universal Unique Identifier) is the name of an individual thing (technically _Document_, e.g., Actor, Item, Journal, etc.) in Foundry. UUIDs can be used in Active Effects and Macros to reference those entities in your game. Examples:
- Actor.FxQrl7ZQCZZ3i6cT
- Compendium.shadowdark.languages.Item.EP8NdjL8B5xXK7u9
- JournalEntry.JcWSKvs3qnWJfHqb

To find an entity's UUID, locate it's sheet in the Foundry sidebar or a Compendium pack. To copy an entity's UUID to your clipboard, click the "passport" icon in the sheet header:

<img width="463" height="334" alt="uuid" src="https://github.com/user-attachments/assets/09f49057-f9e8-4cf9-850a-a64f37def9b3" />

## What's a slugified name?

"Slugifying" text refers to making it **lowercase**, **replacing spaces with hyphens**, and **removing special characters**. This makes it standardized and digestible for processing by code. Active Effect keys expect slugified names for the names of spells, weapons, armor, etc. For example, the key that powers Creeg Greythorn's _Magic Missile Advantage_ ends with the slugified form of the spell:  `system.roll.spell.advantage.magic-missile`.

## What's the difference between an Effect and an Active Effect?

Effect Items have been necessary containers for holding Active Effects and extending them with the capacity for _duration_. Under the hood, Spell Effects, Talents, and Magic Items make use of Effect Items, and independent Effects can be created in Items > Create Item.

However in recent versions of Foundry, Active Effect functionality has become more robust, and duration is now a core Active Effect property. The _Active Effect Document_, released with Foundry 14 (2026), makes Active Effects first-class citizens, and render the Effect Item unnecessary. Effect Items will be removed in a future version of the Shadowdark system.

## How do I add a custom ammo type, like sling bullets?
Currently, ammo types listed in the Weapon Item dropdown are collected from Compendiums. Create a custom Compendium and add the new ammo type.
