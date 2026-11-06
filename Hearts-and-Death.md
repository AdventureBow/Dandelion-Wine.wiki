# Hearts and Death

Hearts are hit points you keep between deaths. Two hit points are one heart. A new player starts at **10 hearts** (20 HP). Keep inventory is on, so a death keeps your items and still runs the heart rules below.

The pack follows the world's difficulty and stores it as Peaceful, Easy, Normal, Hard, or Hardcore. Switching the difficulty does not raise or lower the hearts you already have. A player who is already under the new floor is not healed.

## Losing a heart

Each death removes one heart, until the floor for that difficulty.

| Difficulty | Floor | What a death does |
| --- | --- | --- |
| Peaceful | No loss | Hearts stay where they are. |
| Easy | 9 hearts (18 HP) | A death removes a heart only while you have 10. |
| Normal | 6 hearts (12 HP) | A death removes a heart while you have 7 or more. An unset difficulty uses this same floor. |
| Hard | 3 hearts (6 HP) | A death removes a heart while you have 4 or more. |
| Hardcore | None | Every death removes a heart. At one heart, the next death is final. |

On Hardcore, a death while you still have hearts left respawns you and puts you back in Survival. The last heart does not. Your maximum health is left at 1 HP and the pack does not choose a new respawn for you.

## Getting hearts back

| Food | Hearts gained | Stops at |
| --- | --- | --- |
| Golden apple | 1 | 10 hearts (20 HP) |
| Enchanted golden apple | 1, whether you are under 10 hearts or over | 20 hearts (40 HP) |
| Either apple on Hardcore | 1 | 10 hearts (20 HP) |

The crafted **Enchanted Apple** (lapis around an apple) is a different item. It does not restore hearts. See [Food](Food).

Quartz trim adds its own maximum health on top of this score. That bonus is not part of the apple caps. See [Armor Trims](Armor-Trims).

## Where you come back

Overworld deaths set a respawn point **while the death screen is up**, so the game does not send you to world spawn and then move you.

- The search looks for a safe column **100 to 250 blocks** from where you died: solid footing, air at your feet and head, not lava, fire, or water.
- If your current overworld respawn is **within 300 blocks** of the death, it is left alone.
- If that respawn is farther away, you come back at the new spot this once, and the old spot is written back afterward. That restored spot is forced: breaking the bed does not clear it until you sleep in a bed again.
- With no respawn point, the new spot stays until you sleep.
- A death in the Nether or the End, or an overworld death whose respawn point is in the Nether or the End, uses vanilla respawn.
- If you click Respawn before a safe column is ready, the search stops. You go to the vanilla bed or world spawn. The pack does not teleport you later.

Hard leaves instant respawn off. Hardcore turns instant respawn on only for deaths that still have hearts left, then turns it off again once you are down to one heart.
