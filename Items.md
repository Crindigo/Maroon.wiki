This document explains some item and inventory systems that I hope to put in play.

## Randomized Items

One issue that Sean kept bringing up was randomized items, or at least random properties on base items. A popular way used by other games is to have affixes, like "Greatsword" becoming "Flaming Greatsword of Poison" which is fire-elemental and can inflict the poison status. Affix tiers may also come into play - what about higher levels of the "of Poison" affix that increase the chance of causing its effect? Generation options will likely be available for quests, chests, and mob drops. Stores are another matter, since this is not a single player game we can't have supplies constantly randomizing whenever someone opens the shop interface. It might be possible with some trickery, but I see it being ugly and confusing to follow.

## Item Sets

Another thing is having equipment sets. The editor for this should just be a screen that lets you select equipment pieces, and set bonuses that occur whenever a number of items are equipped at once. Not sure about using fully-blown modifiers, it may be better to have items know set info in their modifiers, so you can make a piece of equipment do something extra if it's part of the complete set.

## Equipment Slots

There should be several more slots than what existed in the ARPG. Based off of games like Diablo or other roguelikes, the slots may include:
* Head (helmet/bandana)
* Neck (necklace/amulet)
* Shoulders (cape/spaulder)
* Primary Hand (weapon/shield)
* Off Hand (weapon/shield/quiver)
* Hands (gloves)
* Wrists (bracer/bracelet)
* Fingers (ring)
* Torso (shirt/armor)
* Waist (belt)
* Legs (pants)
* Feet (boots/shoes)

Some slots may be unavailable to certain races, if not right away then in future versions. When setting equip locations for items/item types, in addition to a list of checkboxes saying where it can be equipped, have another checkbox saying it takes *all* of the selected slots. Alternatively have a separate list of checkboxes for the slots it takes up, so you can still restrict where the user can equip it (so full body armor can only be selected for the torso instead of in the waist or legs slots).

Idea for multi-wield: always allow it, but when setting up item types have an option for toggling an off-hand penalty. Then there can be a passive skill that ignores the penalty. This way you can still equip a non-weapon in your off-hand and not be affected, but to equip two weapons at max effectiveness you'll need a skill.

## Weapon Proficiency (others?)

Maybe not right away, but jobs should be able to have proficiencies with equipment types, so swordsmen do more with a sword than an axe. The ability to train a character to become more proficient (via exp, paying trainers, however) should also be possible at some point. Was thinking about this while imagining a damage formula different from the old RPG: (str * 2) + (weapon_dmg * proficiency) - def

## Weapon Damage

Rather than weapons all give "attack +10" or something, each weapon will instead have damage ranges for each type of physical/magical element. Weapons can of course still raise stats, but this should be a secondary function. Designing this way should make elemental affix addition much easier to manage. So instead of an affix making the weapon 50% electric, and others adding more elements, then merging them together, it could be done like: Short Sword (20-30 slash), Flaming Short Sword (20-30 slash, 5-10 fire).

## Inventory Uniqueness

Items in inventories should have the option of including various metadata and thus being non-stackable. For example, a potion bottle that's half full, a weapon with a charge level, and maybe even food that can rot after a period of time.

## Liquids

Possibly, to reduce duplication, have a parent Liquid API and the ability to make certain items liquid containers. Will need to think about capacity, and restricting the types of liquid that are storable. For example, wooden buckets couldn't store molten metal from an alloy smeltery.

## Crafting

A system should exist for crafting items - any type of item really, though there may be different schools of crafting for different types (alchemy, blacksmithing, etc.) When setting up a crafting recipe, admins would select a target item, the required components, and the skill level necessary to craft it. NPCs/shops may already have a higher skill level and can craft for you, at a price. However, in the long run it may be cheaper to get the tools required for crafting and build up your own skill levels through practice. Item affixes may also play a role here, so higher skill levels can result in good bonuses attached to crafted items.

## Inventory Limits

In the old ARPG, party inventories were limited by the number of characters times 5. So a 4 character party could hold 20 items, 3 characters could hold 15, etc. In Maroon, I would like to organize it a bit deeper - each character can hold 5 items, and the party has its own inventory of 20 or so items no matter the number of characters. When in battle, characters can only use items they have in their own personal inventory. Out of battle they can exchange with the party inventory.

## Item Harvesting

In some locations, there will be places to harvest raw items, mainly components used for further crafting purposes. These items will respawn over time, either randomly or a set time period (chance and timeframe adjustable for each harvest point). Being able to spot these harvesting points may depend on having a minimum talent level - a level 1 blacksmith could spot some copper ore and a couple other things, but a level 10 may be able to discover adamantine, mythril, etc. Certain tools may need to be with the party in order to harvest the items - axe, pickaxe, etc. Tools may also end up being leveled, so your starting pick can't harvest high level ores like adamantine; you'll need to craft or purchase a stronger one. Finally, the really good stuff may be in caves or dungeons infested with strong monsters, making it more risky to search.