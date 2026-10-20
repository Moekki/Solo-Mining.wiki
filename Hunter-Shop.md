# Hunter Shop

> [!NOTE]
> **Solo Mining has no crafting recipes.** All its items come from gates (reward chests, dig sites, the treasure goblin) and from the **Hunter Shop**. The trades below are the "recipes" of the mod.

The Hunter Shop stands in **every waiting room**: a market stall <img src="images/icons/hunter_shop.png" width="24"> with a trader next to it. Right-click either to open the shop. It looks like a large chest with **four tabs** in the bottom row:

| Tab | What it sells |
|---|---|
| <img src="images/icons/golden_apple.png" width="24"> **Supplies** | Food, healing, arrows, torches, a brush for dig sites |
| <img src="images/icons/ender_eye.png" width="24"> **Gate Supplies** | Gate Catalyst, Exit Crystal, Gate Tracker |
| <img src="images/icons/iron_chestplate.png" width="24"> **Gear** | Always **one tier above** your current gear |
| <img src="images/icons/emerald.png" width="24"> **Currency Exchange** | Swap gate currencies, sell them for emeralds |

Click an offer to buy it. The price is taken from your inventory; if your inventory is full, the item drops at your feet. Some offers need a minimum **Hunter Rank** (see [[Hunter Rank and Advancements]]).

> [!TIP]
> Exchanges are slightly lossy on purpose, so you cannot multiply currency by trading back and forth. Emeralds cannot be traded back, and Boss and Dungeon Cores cannot be sold for emeralds – keep them for totems, enchanted golden apples and diamond gear.

Server owners can change every offer and price in `config/solomining_shop.json`, including items from other mods. See [Configuration](Configuration#solomining_shopjson).

*Prices below are the defaults.*

## Supplies

| You pay | | You get | Hunter Rank |
|---|:---:|---|:---:|
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×4** Hunter Coin | ➜ | <img src="images/icons/golden_apple.png" width="32" title="Golden Apple"> **×1** Golden Apple | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | ➜ | <img src="images/icons/cooked_beef.png" width="32" title="Steak"> **×16** Steak | – |
| <img src="images/icons/mana_crystal.png" width="32" title="Mana Crystal"> **×2** Mana Crystal | ➜ | <img src="images/icons/ender_pearl.png" width="32" title="Ender Pearl"> **×4** Ender Pearl | – |
| <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×2** Essence Stone | ➜ | <img src="images/icons/experience_bottle.png" width="32" title="Bottle o' Enchanting"> **×8** Bottle o' Enchanting | – |
| <img src="images/icons/boss_core.png" width="32" title="Boss Core"> **×1** Boss Core | ➜ | <img src="images/icons/enchanted_golden_apple.png" width="32" title="Enchanted Golden Apple"> **×1** Enchanted Golden Apple | B |
| <img src="images/icons/boss_core.png" width="32" title="Boss Core"> **×3** Boss Core | ➜ | <img src="images/icons/totem_of_undying.png" width="32" title="Totem of Undying"> **×1** Totem of Undying | A |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×8** Hunter Coin | ➜ | <img src="images/icons/shield.png" width="32" title="Shield"> **×1** Shield | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | ➜ | <img src="images/icons/torch.png" width="32" title="Torch"> **×32** Torch | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | ➜ | <img src="images/icons/arrow.png" width="32" title="Arrow"> **×32** Arrow | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×3** Hunter Coin | ➜ | <img src="images/icons/brush.png" width="32" title="Brush"> **×1** Brush | – |

## Gate Supplies

| You pay | | You get | Hunter Rank |
|---|:---:|---|:---:|
| <img src="images/icons/gate_fragment.png" width="32" title="Gate Fragment"> **×8** Gate Fragment | ➜ | <img src="images/icons/gate_catalyst.png" width="32" title="Gate Catalyst"> **×1** Gate Catalyst | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×6** Hunter Coin | ➜ | <img src="images/icons/gate_key_fragment.png" width="32" title="Gate Key Fragment"> **×1** Gate Key Fragment | – |
| <img src="images/icons/mana_crystal.png" width="32" title="Mana Crystal"> **×3** Mana Crystal | ➜ | <img src="images/icons/dungeon_exit_crystal.png" width="32" title="Dungeon Exit Crystal"> **×1** Dungeon Exit Crystal | – |
| <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×6** Essence Stone | ➜ | <img src="images/icons/gate_tracker.png" width="32" title="Gate Tracker"> **×1** Gate Tracker | – |

## Currency Exchange

| You pay | | You get | Hunter Rank |
|---|:---:|---|:---:|
| <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×5** Essence Stone | ➜ | <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | ➜ | <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×4** Essence Stone | – |
| <img src="images/icons/frost_shard.png" width="32" title="Frost Shard"> **×3** Frost Shard | ➜ | <img src="images/icons/mana_crystal.png" width="32" title="Mana Crystal"> **×1** Mana Crystal | – |
| <img src="images/icons/abyss_fang.png" width="32" title="Abyss Fang"> **×3** Abyss Fang | ➜ | <img src="images/icons/mana_crystal.png" width="32" title="Mana Crystal"> **×1** Mana Crystal | – |
| <img src="images/icons/gate_fragment.png" width="32" title="Gate Fragment"> **×16** Gate Fragment | ➜ | <img src="images/icons/dungeon_core.png" width="32" title="Dungeon Core"> **×1** Dungeon Core | – |
| <img src="images/icons/dungeon_core.png" width="32" title="Dungeon Core"> **×2** Dungeon Core | ➜ | <img src="images/icons/boss_core.png" width="32" title="Boss Core"> **×1** Boss Core | – |
| <img src="images/icons/ancient_relic.png" width="32" title="Ancient Relic"> **×1** Ancient Relic | ➜ | <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×3** Essence Stone | – |
| <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×3** Essence Stone | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×1** Emerald | – |
| <img src="images/icons/mana_crystal.png" width="32" title="Mana Crystal"> **×2** Mana Crystal | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×1** Emerald | – |
| <img src="images/icons/frost_shard.png" width="32" title="Frost Shard"> **×4** Frost Shard | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×1** Emerald | – |
| <img src="images/icons/abyss_fang.png" width="32" title="Abyss Fang"> **×4** Abyss Fang | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×1** Emerald | – |
| <img src="images/icons/gate_fragment.png" width="32" title="Gate Fragment"> **×6** Gate Fragment | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×1** Emerald | – |
| <img src="images/icons/ancient_relic.png" width="32" title="Ancient Relic"> **×1** Ancient Relic | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×2** Emerald | – |
| <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | ➜ | <img src="images/icons/emerald.png" width="32" title="Emerald"> **×2** Emerald | – |

## Gear

| Tier | | Price per armor piece | Price per tool or weapon | Hunter Rank |
|---|---|---|---|:---:|
| 1 – Leather armor / wooden tools | <img src="images/icons/leather_chestplate.png" width="32"> <img src="images/icons/wooden_sword.png" width="32"> | <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×1** Hunter Coin | – |
| 2 – Chainmail armor / stone tools | <img src="images/icons/chainmail_chestplate.png" width="32"> <img src="images/icons/stone_sword.png" width="32"> | <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×3** Hunter Coin | <img src="images/icons/hunter_coin.png" width="32" title="Hunter Coin"> **×2** Hunter Coin | – |
| 3 – Iron armor and tools | <img src="images/icons/iron_chestplate.png" width="32"> <img src="images/icons/iron_sword.png" width="32"> | <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×6** Essence Stone | <img src="images/icons/essence_stone.png" width="32" title="Essence Stone"> **×4** Essence Stone | – |
| 4 – Diamond armor and tools | <img src="images/icons/diamond_chestplate.png" width="32"> <img src="images/icons/diamond_sword.png" width="32"> | <img src="images/icons/boss_core.png" width="32" title="Boss Core"> **×2** Boss Core | <img src="images/icons/boss_core.png" width="32" title="Boss Core"> **×1** Boss Core | C |

### How the Gear tab works

The Gear tab looks at your current equipment and only offers the **next tier**:

- **Armor** follows the best armor you are **wearing**.
- **Weapons and tools** follow the best tier **anywhere in your inventory** (so swapping items around does not get you cheaper offers).
- Diamond is the highest tier sold. **Netherite is never sold.** Once you have diamond, the tab shows a note instead of offers.

Remember: better gear means higher-ranked gates (see [[Gates and Ranks]]).
