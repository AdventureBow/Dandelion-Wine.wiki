# Known Limits

Things that look like bugs and are consequences of how a data pack is allowed to work, plus one real load error.

## Reload and old worlds

- `/reload` does not rewrite chests that already exist, librarians who already have offers, or mansions that already generated. New chunks and villagers who take the job again use the new rules.
- After a reload, move bone meal once before the extra plant growth will see it. The mark is applied when the stack enters your inventory.

## Enchanting table

The table checks compatibility only inside the offer it is rolling. It does not look at enchantments already on the item. A second visit can put Breach on a Sharpness sword. The anvil and `/enchant` refuse that pair. One fresh roll will not offer both.

## Hearts and quartz

Quartz trim health is added on top of the heart score. Hardcore food stops at 10 hearts. Quartz does not.

Switching difficulty never edits the hearts you already have. Dropping from Hard to Peaceful does not refund a heart. Rising from Peaceful to Hard does not take one until you die.

## Respawning early

If you respawn before a safe column is armed (the chunk is not ticking yet, or 25 footing rolls fail), you go to the vanilla spawn or bed. The pack does not move you after that.

A respawn point the pack writes back is forced. Breaking that bed does not clear it until you sleep in a bed again.

## Items in containers

Effect foods, the anvil-cost cap, and Unbreakable apply when the item is in your inventory or worn. A stack inside a chest, shulker, or item frame keeps the components it was stored with. Mending's passive repair runs only while the item is equipped.

## Mycelium bone meal

`dandelion:bonemeal/try_mushroom` fails to load on Minecraft 26.2. The line that flips a coin is read as a macro. A bone meal click aimed at mycelium can error instead of placing a mushroom. The other bone meal plants are separate functions and still load.

## What a data pack cannot do

- It cannot change the three offers on the vanilla enchanting table, and it cannot read chiseled bookshelves into that screen.
- It cannot leave an enchanted book in the anvil. The book is spent when you take the result.
- It cannot change the default components of a vanilla item. Food and enchantment edits apply to a stack, a drop, or a crafting result.
- It cannot put Looting on a trident or Power on a crossbow by emptying an exclusive-set tag. Those enchantments have their own item lists, and those lists were left vanilla.
