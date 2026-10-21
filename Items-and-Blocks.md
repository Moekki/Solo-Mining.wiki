# Items and Blocks

All items are in the **Solo Mining** creative tab. None of them is crafted – see [[Hunter Shop]] for how to get them.

## Tools

| | Item | Use | How to get |
|---|---|---|---|
| <img src="images/icons/gate_catalyst.png" width="48"> | **Gate Catalyst** | Right-click: a gate opens next to you. Its rank comes from your current gear. Stacks to 16. | Shop: 8 Gate Fragments |
| <img src="images/icons/gate_tracker.png" width="48"> | **Gate Tracker** | Right-click: a marker on your screen points to your nearest active gate. | Shop: 6 Essence Stones |
| <img src="images/icons/dungeon_exit_crystal.png" width="48"> | **Dungeon Exit Crystal** | Right-click **inside a gate** to leave. The run stays open – `/solomining return` takes you back. Does not work in a running Red Gate. | Given when you enter a gate, **taken back when you leave**. Shop: 3 Mana Crystals |

## Currencies

| | Item | Mainly from | Used for |
|---|---|---|---|
| <img src="images/icons/hunter_coin.png" width="48"> | **Hunter Coin** | Every reward chest, dig sites | Supplies, gear tiers 1–2, Gate Key Fragments |
| <img src="images/icons/essence_stone.png" width="48"> | **Essence Stone** | Reward chests (Volcanic Depths especially), dig sites | Bottles o' Enchanting, iron gear, Gate Tracker |
| <img src="images/icons/mana_crystal.png" width="48"> | **Mana Crystal** | Reward chests (Overgrown Ruin especially), dig sites | Ender Pearls, Exit Crystal |
| <img src="images/icons/gate_fragment.png" width="48"> | **Gate Fragment** | Reward chests (always from rank C, Abyssal Void especially) | **Gate Catalyst**, Dungeon Cores |
| <img src="images/icons/gate_key_fragment.png" width="48"> | **Gate Key Fragment** | Reward chests (more in Elite, Boss and Red Gates), vault chests | Collectible; can be bought for 6 Hunter Coins |
| <img src="images/icons/frost_shard.png" width="48"> | **Frost Shard** | Ice Wasteland | Exchange for Mana Crystals or emeralds |
| <img src="images/icons/abyss_fang.png" width="48"> | **Abyss Fang** | Deep Cave | Exchange for Mana Crystals or emeralds |
| <img src="images/icons/ancient_relic.png" width="48"> | **Ancient Relic** | Sand Temple, dig sites | Exchange for Essence Stones or emeralds |
| <img src="images/icons/dungeon_core.png" width="48"> | **Dungeon Core** | Boss reward chests | Boss Cores |
| <img src="images/icons/boss_core.png" width="48"> | **Boss Core** | Boss reward chests from rank S+ (35%), or 2 Dungeon Cores | **Enchanted Golden Apple, Totem of Undying, diamond gear** |

> [!IMPORTANT]
> **Boss Cores are the end-game currency.** They buy the strongest items in the shop and cannot be sold for emeralds. Do not trade them away lightly.

## Gate gear

Every boss has its own set: **four armor pieces and a blade**. The values lie **between diamond and netherite** – netherite stays the best you can forge, but a **complete set gives a set bonus** that protects against exactly the dangers of its area, and the blade carries its boss's power.

<img src="images/gear_sets.png" width="600">

Each set has its **own colors and its own blade shape**, so none of it can be mistaken for vanilla armor or tools.

| Set | Helmet | Chest | Legs | Boots | Blade | Set bonus (all four pieces) | Blade hits |
|---|---|---|---|---|---|---|---|
| **Brood** (Deep Cave) | <img src="images/icons/brood_helmet.png" width="32"> | <img src="images/icons/brood_chestplate.png" width="32"> | <img src="images/icons/brood_leggings.png" width="32"> | <img src="images/icons/brood_boots.png" width="32"> | <img src="images/icons/brood_blade.png" width="32"> Brood Fang | Night vision, immune to poison | poison |
| **Colossus** (Ice Wasteland) | <img src="images/icons/colossus_helmet.png" width="32"> | <img src="images/icons/colossus_chestplate.png" width="32"> | <img src="images/icons/colossus_leggings.png" width="32"> | <img src="images/icons/colossus_boots.png" width="32"> | <img src="images/icons/colossus_blade.png" width="32"> Colossus Cleaver | Never freezes, immune to slowness | slow down |
| **Pharaoh** (Sand Temple) | <img src="images/icons/pharaoh_helmet.png" width="32"> | <img src="images/icons/pharaoh_chestplate.png" width="32"> | <img src="images/icons/pharaoh_leggings.png" width="32"> | <img src="images/icons/pharaoh_boots.png" width="32"> | <img src="images/icons/pharaoh_blade.png" width="32"> Pharaoh's Khopesh | Immune to hunger and blindness | weaken |
| **Tyrant** (Volcanic Depths) | <img src="images/icons/tyrant_helmet.png" width="32"> | <img src="images/icons/tyrant_chestplate.png" width="32"> | <img src="images/icons/tyrant_leggings.png" width="32"> | <img src="images/icons/tyrant_boots.png" width="32"> | <img src="images/icons/tyrant_blade.png" width="32"> Tyrant's Edge | Fire resistance | set on fire |
| **Treant** (Overgrown Ruin) | <img src="images/icons/treant_helmet.png" width="32"> | <img src="images/icons/treant_chestplate.png" width="32"> | <img src="images/icons/treant_leggings.png" width="32"> | <img src="images/icons/treant_boots.png" width="32"> | <img src="images/icons/treant_blade.png" width="32"> Treant Thorn | Slow regeneration | root in place |
| **Void** (Abyssal Void) | <img src="images/icons/void_helmet.png" width="32"> | <img src="images/icons/void_chestplate.png" width="32"> | <img src="images/icons/void_leggings.png" width="32"> | <img src="images/icons/void_boots.png" width="32"> | <img src="images/icons/void_blade.png" width="32"> Void Edge | Immune to darkness and weakness | wither |

**Stats:**
- **Armor:** same armor points as diamond (3/8/6/3), toughness 2.5 (diamond 2, netherite 3), a little knockback resistance, diamond durability.
- **Blade:** 7.5 attack damage (diamond 7, netherite 8), attack speed 1.6, 1800 durability.
- Everything is **fire resistant** (does not burn in lava), can be **enchanted** like diamond, and is **repaired with Boss Cores** in an anvil.

> [!IMPORTANT]
> **Where to get it:** only from the **boss chest** of the matching area, **from rank C**. Each piece has its own chance (5% plus 1.5% per rank step). Server owners can change this in [`solomining_loot.json`](Configuration#solomining_lootjson).

The set bonus only works while you wear **all four pieces of the same set**; the tooltip shows it.

## Blocks

| | Block | |
|---|---|---|
| <img src="images/icons/mining_portal.png" width="48"> | **Solo Mining Gate** | The purple gate surface. Stand in it for 3 seconds to enter. Unbreakable. |
| <img src="images/icons/exit_portal.png" width="48"> | **Exit Gate** | The turquoise gate surface in the waiting room and next to the reward chest. |
| <img src="images/icons/gate_frame.png" width="48"> | **Gate Frame** / **Gate Frame Light** | The frame around every gate. Unbreakable and explosion-proof, so gates cannot be mined for gold. No item form. |
| <img src="images/icons/ready_pedestal.png" width="48"> | **Ready Pedestal** | Right-click in the waiting room to mark yourself ready. |
| <img src="images/icons/hunter_shop.png" width="48"> | **Hunter Shop** | Market stall; right-click to open the shop. Also works when placed in your own world (creative). |

All gate blocks only exist where the mod places them, and they disappear again when the gate closes.
