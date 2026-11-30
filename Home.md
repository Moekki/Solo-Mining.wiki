<p align="center"><img src="images/mobs/cave_crawler.png" width="420" alt="Cave Crawler"></p>

# Solo Mining

**Gates are opening in your world.** Inspired by *Solo Leveling*, Solo Mining adds dimensional gates that appear near players. Step through one and you enter a whole valley full of monsters: clear the combat zones, defeat the elite guardian, survive the boss entrance and claim the reward chest. Every gate is generated fresh, and its rank is based on the gear you carry.

> [!IMPORTANT]
> **Solo Mining is needed on both the client and the server**, together with **GeckoLib** for your Minecraft version and loader. On Fabric you also need **Fabric API**. See [Supported versions](#supported-versions).

## Highlights

| | |
|---|---|
| <img src="images/icons/mining_portal.png" width="32"> **Gates with ranks** | Ranks E to S\*. The rank depends on your armor and weapon, so the challenge grows with you. → [[Gates and Ranks]] |
| <img src="images/icons/gate_frame.png" width="32"> **Open valleys** | No closed rooms: each gate is a valley under the open sky with combat zones, passes, caves and landmarks across 6 area types and 12 landscapes. → [[Areas and Landscapes]] |
| <img src="images/icons/boss_core.png" width="32"> **Twelve bosses with phases** | Two rulers for every area, each with its own signature attack, plus 17 shared abilities, enrage and last-stand phases, and an entrance in darkness. → [Monsters](Monsters#bosses) · [[Running a Gate]] |
| <img src="images/icons/abyss_fang.png" width="32"> **Own monsters** | 29 custom creatures in Minecraft style – four for each area, some that roam every gate, and a treasure thief. Each with its own sounds and particles, some attack from range. → [[Monsters]] |
| <img src="images/icons/ancient_relic.png" width="32"> **Secrets** | Hidden vaults, mimics, buried treasure, caves and hidden traps. Optional event zones: Trial Shrine, Ambush and Seals. → [[Secrets and Traps]] · [Event zones](Running-a-Gate#event-zones) |
| <img src="images/icons/enchanted_golden_apple.png" width="32"> **Real rewards** | Enchanted books (even Mending), potions, smithing templates and more – and server owners decide what drops. → [Running a Gate](Running-a-Gate#rewards) · [Configuration](Configuration#solomining_lootjson) |
| <img src="images/icons/void_chestplate.png" width="32"> **Gate gear** | Six armor sets with a blade, one per boss, with a set bonus against the dangers of its area. → [Items and Blocks](Items-and-Blocks#gate-gear) |
| <img src="images/icons/hunter_coin.png" width="32"> **Hunter Shop and Hunter Rank** | Spend gate currencies at the trader, climb from Hunter Rank E to S. → [[Hunter Shop]] · [[Hunter Rank and Advancements]] |
| <img src="images/icons/dungeon_exit_crystal.png" width="32"> **Fair death rules** | Rescue, Drop or Hardcore, announced before you start. → [[Death Modes]] |
| <img src="images/icons/gate_tracker.png" width="32"> **14 languages** | English, German, Spanish, French, Turkish, Russian, Ukrainian, Polish, Italian, Brazilian Portuguese, Simplified and Traditional Chinese, Japanese and Korean – plus regional variants. Corrections from native speakers are welcome. |

## Pages

**Playing**
- [[Getting Started]] – your first gate in five minutes
- [[Gates and Ranks]] – how the rank is chosen, gate types, gate modifiers
- [[Running a Gate]] – waiting room, valley, elite guardian, boss, rewards, event zones, time limit, leaving
- [[Death Modes]]
- [[Areas and Landscapes]]
- [[Monsters]]
- [[Secrets and Traps]]

**Reference**
- [[Items and Blocks]] – tools, currencies, gate gear, blocks
- [[Hunter Shop]] – all trades with their prices
- [[Hunter Rank and Advancements]]
- [[Commands]]
- [[Configuration]] – every option explained
- [[Compatibility and API]] – integrations, data-driven extension points, IDs
- [[FAQ and Troubleshooting]]

## Supported versions

Solo Mining is the same mod on every version and loader – gameplay, items, commands and config files are identical. Pick the file that matches your game.

| Minecraft | Fabric | Forge | NeoForge | Java |
|---|:---:|:---:|:---:|:---:|
| 26.3 | ✅ | ✅ | ✅ | 25 |
| 26.2 | ✅ | ✅ | ✅ | 25 |
| 26.1.2 | ✅ | ✅ | ✅ | 25 |
| 1.21.1 | ✅ | ✅ | ✅ | 21 |

**Required on every loader:** GeckoLib for your Minecraft version (GeckoLib 4 on 1.21.1, GeckoLib 5 on 26.x). **On Fabric** additionally Fabric API; on Fabric 1.21.1 use Fabric Loader 0.17 or newer.

> [!NOTE]
> Optional integrations (PartyLink, Loyal Companions) only work where those mods exist for your version and loader. Without them, Solo Mining runs normally – see [[Compatibility and API]].
