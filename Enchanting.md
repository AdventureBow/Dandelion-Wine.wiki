# Enchanting

Level I books are crafted. Higher levels still come from the anvil, by combining two books of the same enchantment, or from loot that was never turned into a flat level I roll. The enchanting table still works. It offers the usual non-treasure pool. It does **not** look at enchantments already on the item, so a second visit can still add an enchantment the anvil would refuse. The anvil and `/enchant` do check.

Enchanted books are consumed when you apply them, the same as vanilla. Anvil prior-work penalty is left alone through 4. At 5 or higher, the next time that item is in your inventory, either hand, the cursor, or a worn armor slot, the penalty is set back to 4. Items sitting in a chest keep their penalty until you pick them up. A single combine that already costs 40 levels can still be Too Expensive.

## What can share an item

| Group | Rule |
| --- | --- |
| Sharpness, Density, and Breach | These three refuse each other. |
| Smite, Bane of Arthropods, and Impaling | These combine with each other, and with Sharpness, Density, or Breach. |
| Sharpness, Smite, Bane of Arthropods, and Impaling | These four still combine with each other. |
| Protection, Fire Protection, Blast Protection, Projectile Protection, and Thorns | These combine. Damage reduction still caps at the vanilla protection factor of 20 (80%). |
| Infinity and Mending | These combine on a bow. Mending is treasure, so the enchanting table will not offer it. Use an anvil. |
| Multishot and Piercing | These combine. |
| Fortune and Silk Touch | These stay exclusive. |
| Riptide, Loyalty, and Channeling | These stay exclusive. |
| Frost Walker and Depth Strider on boots | These stay exclusive. |

Unbreaking and Mending are not in the Sharpness / Density / Breach refusal, so both can sit on a Density mace.

## Where an enchantment can go

| Enchantment | Items |
| --- | --- |
| Sharpness | Swords, spears, axes, maces, and tridents. The enchanting table can offer it on all of those. |
| Breach | The same set: swords, spears, axes, maces, and tridents. |
| Density | Maces only. |
| Smite and Bane of Arthropods | Their vanilla items: swords and spears first, and also axes and maces. Not tridents. |
| Impaling | Tridents only. |
| Looting | Swords and spears, as in vanilla. Not tridents. |
| Power and Infinity | Bows only. Not crossbows. |

Pickaxes, shovels, and hoes do not take Sharpness or Breach.

## Mending

Mending still repairs from experience, at the vanilla rate. It also repairs while the item is **equipped**: each such item has a 1% chance per tick to regain 1 durability, about once every 5 seconds on average. Equipped means main hand, off hand, armor, or a body slot, on any living holder, including mobs and armor stands. Items in your inventory, a chest, an item frame, or on the ground do not tick.

The anvil cost of Mending is 4.

## Unbreakable

`dandelion:unbreakable` is a custom enchantment for anything with durability. While it is on an equipped item, damage to that item is removed. It has no crafting recipe. A warden drops the book half the time, next to the sculk catalyst. See [Loot](Loot).

There is a separate thrown-eye behavior for the Eye of Ender. See [Crafting](Crafting).
