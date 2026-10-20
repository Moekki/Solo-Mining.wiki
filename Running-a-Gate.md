# Running a Gate

A run has four stages: **waiting room → valley → boss → reward**.

## Waiting room

Entering a gate takes you to the waiting room, a small platform in the gate world.

| | |
|---|---|
| <img src="images/icons/ready_pedestal.png" width="32"> **Ready Pedestal** | Right-click to mark yourself ready. The run starts when all players are ready, or 90 seconds after the waiting room opened (as long as at least one player is ready). |
| <img src="images/icons/hunter_shop.png" width="32"> **Hunter Shop** | The trader and his stall. Right-click either one. See [[Hunter Shop]]. |
| <img src="images/icons/exit_portal.png" width="32"> **Exit Gate** | Turquoise gate back to the spot where you entered. |

The waiting room tells you everything about the gate: **rank, gate type, modifiers, death mode** and whether it is a **Red Gate**. This is your last chance to turn back.

> [!NOTE]
> **Your armor is locked** once the run starts. The rank was calculated from your gear, so you cannot swap in better armor afterwards. Weapons, food and everything else stay free.

## Building the valley

After the start, the valley is generated piece by piece so the server keeps running smoothly. The progress is shown in the action bar. At 100% the screen fades to black and you are teleported to the head of the valley.

## The valley

The valley is a landscape under the open sky:

- **Combat zones** – flat areas with rock ridges, platforms, ruins and a landmark. Monsters wait here.
- **Passes** – walkable paths between the zones, with mountain ridges in between.
- **Side zones** – dead ends with loot or traps.
- An **invisible wall** at the border keeps you from climbing out. If you still fall into the void, you are brought back to your world (the run stays open).

The **info box** at the top of the screen shows the gate, how many monsters are left and the remaining time.

> [!TIP]
> Blocks in the gate cannot be broken or placed – except **ore veins**, which are there to be mined, and the hatch of the hidden vault (see [[Secrets and Traps]]).

## Elite guardian

From **rank A** there may be an **elite guardian**, from **rank S** there always is one (Elite Gates and Red Gates always have one). It appears **after all normal monsters have fallen**, has 2.75× health and 1.5× damage, and must die before the boss can appear. It leaves its **own reward chest**.

## The boss

When the last monster (or the elite guardian) falls, **darkness covers every player for four seconds** – and when the sight returns, the boss is there.

Bosses have three phases:

| Phase | When | What changes |
|---|---|---|
| **Normal** | above 50% health | Normal abilities |
| **Enraged** | below 50% | Shorter cooldowns, stronger abilities, new abilities |
| **Last Breath** | below 25% | The most dangerous abilities |

Before an ability hits, the boss warns with **particles and a sound** (1.5 seconds). Abilities:

| Ability | Area | From phase | Effect |
|---|---|---|---|
| Shadow Summon | all | Normal | Summons minions |
| Shockwave | all | Normal | Knocks everyone back |
| Void Salvo | all | Normal | Homing projectiles |
| Collapse | all | Normal | Rocks fall from above |
| Curse | all | Enraged | Weakness |
| Plague Cloud | all | Enraged | Damaging cloud |
| Aegis | all | Enraged | Short shield around the boss |
| Last Stand | all | Last Breath | The boss unleashes everything |
| Frost Field, Glacial Chains, Blizzard | Ice | Normal / Enraged | Frozen ground, rooted legs, blinding snow |
| Sand Tomb, Scorching Winds, Tomb Quake | Sand (and Volcanic) | Normal / Enraged | Sand traps, burning winds, pull to the centre |
| Abyss Web, Shadow Blink, Abyss Roar | Cave (and Ruin, Abyss) | Normal / Enraged | New beasts, teleport next to you, darkness |

## Rewards

When the boss dies, a **reward chest** opens in the boss zone, with an **Exit Gate** right next to it. The loot depends on the rank, the gate type, the area and the modifiers:

- Hunter Coins, Essence Stones, Mana Crystals, Gate Fragments, Gate Key Fragments
- The area's own currency (see [[Items and Blocks]])
- Dungeon Cores, and from rank S+ a 35% chance for a Boss Core
- Vanilla treasure: diamonds, emeralds, gold, experience bottles, and at high ranks netherite scrap, echo shards and nether stars
- **Extra loot** (each with its own chance): **enchanted books** – Mending from rank A –, an enchanted diamond sword or bow, healing and strength potions (fire resistance in the Volcanic Depths), golden apples, an **armor trim template** matching the area, the **netherite upgrade template** from rank S, rare music discs, and a Heart of the Sea in Treasure Gates. The elite guardian's chest and secrets (vault, mimic, treasure goblin) have their own extra loot too.

> [!TIP]
> Server owners can change all extra loot – chances, items, enchantments, potions, which chest, which rank, area or gate type – in `config/solomining_loot.json`. See [Configuration](Configuration#solomining_lootjson).

You also get experience, **Hunter points** (see [[Hunter Rank and Advancements]]) and possibly advancements. Gate monsters themselves do not drop their usual vanilla loot.

## Time limit

Each run has a time limit: **20 minutes + 5 per rank step** (rank E 20 min, S\* 55 min). The clock only runs while someone is inside the valley. Warnings come at 5 minutes and 1 minute. When time runs out, the run **fails**: the monsters vanish and everybody is sent home without reward.

## Leaving and coming back

| Way out | |
|---|---|
| <img src="images/icons/exit_portal.png" width="24"> **Exit Gate** | In the waiting room, and next to the reward chest after the boss. |
| <img src="images/icons/dungeon_exit_crystal.png" width="24"> **Exit Crystal** | Right-click anywhere in the gate. |
| `/solomining exit` | Same as the crystal. |

You land where you entered the gate. **The run stays open**: `/solomining return` takes you back to where you left off, and the paused clock continues.

> [!IMPORTANT]
> **Logging out inside a gate:** when you log back in, you wake up in your world, and `/solomining return` brings you back into the run. **Exception: Red Gates** keep you inside – see [Gates and Ranks](Gates-and-Ranks#red-gates).

When a run is over and everybody has left, the gate in your world disappears. Finished gates are removed from the gate world after 10 minutes.

## Playing together

- Everyone who enters the same gate joins the same run. With `portalAccessMode` server owners can limit who may enter (see [[Configuration]]).
- More ready players mean a little more monster damage and a few more monsters per player; with 3 or more ready players the rank goes up one step.
- With **PartyLink** installed, a party counts as one group for natural gates. With **Loyal Companions**, companions can fight along, but deal at most 3 damage per hit to gate monsters.
