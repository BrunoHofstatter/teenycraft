# Source Game Reference — *Teeny Titans 2 (Teen Titans Go! Figure!)*

> **Scope & Strict Rule:** This folder contains **purely observational documentation** of the original mobile game *Teeny Titans 2 / Teen Titans Go! Figure!* extracted from a complete main-story playthrough. It is kept separate from `docs/` and makes **zero mod design decisions** — treat it as a factual reference library of how the original game works, looks, and feels.

## Source Playthrough & Extraction Methodology

- **Video:** *COMPLETE GAMEPLAY - Teeny Titans 2 - Teeny Titans Go! Figure (iOS & Android)* (`GAMEPLAYBOX`)
- **URL:** `https://www.youtube.com/watch?v=D9MOyOgaEOo`
- **Original Duration:** `02:53:36` (`10,416` seconds)
- **Processing Pipeline:**
  - Cropped strictly to the `538×720` center game viewport (removing YouTube overlays) with the exact original video timestamp (`ORIG HH:MM:SS`) stamped in a 24px header above the frame.
  - Detected **30 battles** (`72.1 min` / `41.5%` of footage). Kept **100% of all non-battle footage**, **3 full battles uncut** (Battle #1 Tutorial, Battle #16 Mid-game vs. Alpha-Red, Battle #30 Final Boss vs. Slade), and the **first 12s + last 12s** of the other 27 battles (preserving every opponent reveal, team preview, victory screen, XP/coin payout, and cutscene).
  - Split into **18 chunks** (`118.6 min` total, `2.1–8.2 min` each) and inspected with a **two-pass visual workflow** (overview pass + high-resolution zoom pass on every dialogue, menu, shop, map, and reward screen).
- **Timestamp Citations:** Every `[ORIG HH:MM:SS]` timestamp in these docs points directly to the original YouTube playthrough.

---

## Topic Reference Documents

| Document | Size | What It Covers |
| :--- | ---: | :--- |
| [01-story-and-quests.md](01-story-and-quests.md) | 51 KB | Full chronological main story arc (Prologue + Acts I–VI), all 23 Story Mission steps & progression gates, 9 tracked Side Missions + 13 unaccepted purple-star NPCs, Daily Mission Board, T-Communicator inbox, Key Items (`YOU GOT A THINGY!`), comedy beats, and source-video edit cuts. |
| [02-cities-maps-and-locations.md](02-cities-maps-and-locations.md) | 63 KB | World atlas for **Jump City** (incl. Movie Lot & Shady District), **Gotham City** (incl. GCPD, Iceberg Lounge, Wayne Manor, Batcave), **Metropolis** (incl. Hall of Justice & Park), and **Titans Tower** — streets, interiors, weather/day-night, highway exits, manhole warps, map UI, and every hidden secret/prop. |
| [03-npcs-challengers-and-tournaments.md](03-npcs-challengers-and-tournaments.md) | 77 KB | Complete NPC directory by city/location, all overworld & story challengers with enemy teams/levels/accessories, complete breakdowns of all **5 Story Tournaments** (ladders, opponents, Mystery Tofu crates, trophies, unlocks), and the catalog of all **7 observed Random Battle Modifiers**. |
| [04-shops-economy-and-progression.md](04-shops-economy-and-progression.md) | 50 KB | Physical pegboard & 5-item cart shopping UX (flicking front boxes for hidden rares, green Restock button, mint-in-box mission prompts, receipts), full inventory/price tables for all shops, **Rainbow Raider's Repaint Shop** & tokens, `Breaking News!` flash sales, coin sources/sinks, XP split formulas (`100%/50%/20%/0%`), and `LVL 3 / 5 / 10` leveling milestones. |
| [05-combat-systems-and-mechanics.md](05-combat-systems-and-mechanics.md) | 81 KB | Battle Console & 6-Class Type Advantage Wheel, Team Synergies (`Titans!`, `BBRae!`, `Bumgorf!`), real-time Battle Bar & slot mechanics, full catalog of observed abilities/buffs/debuffs/traps/portals, Battle Accessories & battery markers, Mod Chips, Mystery `?` Tofu roulette, mid-battle coins, arenas, and deep breakdowns of Battles #1, #16, and #30 (plus solo bosses Batman & Coach Alfred). |
| [06-ui-menus-and-game-feel.md](06-ui-menus-and-game-feel.md) | 61 KB | Title screen, permanent Titan elevator, Overworld HUD & News Ticker, T-Pad / `MY SQUAD` / Inbox / Mission Wheel / Awards UI, transitions (`THE DAY` sun splash, Robin `"R"` wipe, lightning split, pixel-cube spawn), comic popups & anime cut-ins, VO/audio/humor patterns, and a 26-item "Little Things" world-life checklist. |

---

## Raw Chronological Chunk Logs (`raw-logs/`)

All 18 raw timestamped observation logs (`621 KB` total) are preserved intact so no minor detail is ever lost during synthesis:

| Chunk | Original Video Span | Primary Focus |
| :--- | :--- | :--- |
| [chunk_01.md](raw-logs/chunk_01.md) | `00:00:00 – 00:06:28` | Title screen, Hooded Hood intro, **Full Battle #1 (Tutorial)**, time skip, Titan elevator select, Jump City & `Teeny R Us` pegboard, Radical Beast Boy & Tofu tutorial |
| [chunk_02.md](raw-logs/chunk_02.md) | `00:06:34 – 00:17:00` | Level-up cards, `Toyman's Toys` peek-behind-peg, Justice League lawsuit hook, 5-figure Jump City exit gate, Shady District hidden Riddler box, Gizmo & Kitten fights |
| [chunk_03.md](raw-logs/chunk_03.md) | `00:19:02 – 00:27:02` | `Control Freak's Tech Shop`, Nap Hotel (`THE DAY`), `Toyman's` deep-peg rares & Restock button, T-Pad 6-slot squad UI, Jump City balloons, Daily Board, Beach Riddler box & starfish |
| [chunk_04.md](raw-logs/chunk_04.md) | `00:27:02 – 00:32:18` | Highway exit to Gotham, rainy Gotham arrival, hidden `Curse Chip` tutorial, GCPD Rooftop & Commissioner Gordon (`BRIGHT IDEA`), Dr. Light confrontation |
| [chunk_05.md](raw-logs/chunk_05.md) | `00:35:26 – 00:41:24` | `LVL 5` Figure Customization unlock, first Accessory (`Birdarang`) tutorial, T-Communicator inbox, **Rainbow Raider's Repaint Shop**, Gotham landmarks, Talon Agent fight |
| [chunk_06.md](raw-logs/chunk_06.md) | `00:44:44 – 00:54:44` | `W Toys` (Wayne Toys) deep browse, snowy Gotham waterfront, **Iceberg Lounge Winter Classic** Rounds 1–3 (`HOT POTATO`, `WAFFLE MANIA`, Team Heal Tofu) |
| [chunk_07.md](raw-logs/chunk_07.md) | `00:58:00 – 01:00:06` | Winter Classic Revive Tofu node & Finals intro vs. **The Penguin** |
| [chunk_08.md](raw-logs/chunk_08.md) | `01:01:50 – 01:09:50` | Penguin defeated & Trophy, Captain Cold's Ice Lightbulb, GCPD night Bat-Signal melt, `I, M, R, I, C, H.` keypad code, Prince Scamiand'r email, `BREAKING NEWS!` sale, `FALAFEL!` shop, Wayne Manor foyer |
| [chunk_09.md](raw-logs/chunk_09.md) | `01:09:50 – 01:18:56` | Wayne Manor secrets (broom closet painter, portrait coins, bathtub Alfred, toilet warp to Batcave), Batcave Riddler box, Batcow battle, sick Batman bedroom cutscene, optional `LVL 20` Batman intro |
| [chunk_10.md](raw-logs/chunk_10.md) | `01:20:40 – 01:34:08` | Batman defeated, `LVL 10` Ability Customization tutorial (`250` coins, live rescaling), Wayne Manor gym, **Alfred's Training Regimen** Rounds 1–3 (`CRAZY TOFU`, `SPICY TOFU`) |
| [chunk_11.md](raw-logs/chunk_11.md) | `01:35:56 – 01:41:16` | **Full Battle #16 vs. Alpha-Red** (deep mid-game combat mechanics/synergies/traps/waffles), Heal Tofu crate, and **Coach Alfred** (`LVL 16` solo boss) intro |
| [chunk_12.md](raw-logs/chunk_12.md) | `01:43:32 – 01:51:34` | Alfred unlocked, **Metropolis** arrival, manhole warp tutorial, Hall of Justice intercom, Easter Bunny burrow & egg hunt, John Stewart's Green Lantern trampoline, **Hawkgirl's Treetop Tourney** Rounds 1–2 (`DANCE PARTY!`) |
| [chunk_13.md](raw-logs/chunk_13.md) | `01:52:08 – 01:57:04` | Treetop Tourney Round 3 vs. Supergirl (`FIG FLIPPER`), Team Heal crates, and **Hawkgirl** final boss intro |
| [chunk_14.md](raw-logs/chunk_14.md) | `01:58:38 – 02:04:54` | Hawkgirl unlocked, Metropolis Easter Eggs #3–#6, `SATISFY THE EASTER BUNNY`, Hall of Justice burrow entry, Gayle from HR (`Superman's Underpants`), Hall of Justice interior, Wonder Woman intro |
| [chunk_15.md](raw-logs/chunk_15.md) | `02:08:24 – 02:16:24` | Wonder Woman defeated, Future Robin glowing crystal quest, Jump City **Movie Lot** 10-figure mint-in-box bribe (5-cart cap & `HOLD IT!` prompt), Movie Lot map, Closed Set, Booster Gold intro |
| [chunk_16.md](raw-logs/chunk_16.md) | `02:16:24 – 02:32:18` | **Booster Gold's Assistant Tryouts** Rounds 1–5 (`MR. FREEZE'S SKILL CHILL`, `CRAZY TOFU`, `Bumgorf!` synergy, Booster Gold finalist intro) |
| [chunk_17.md](raw-logs/chunk_17.md) | `02:35:48 – 02:45:40` | Booster Gold unlocked & Crew Badge, Closed Movie Set Superman reveal, **S.L.A.D.E. Law Office** mech-tower twist, **Slade's Final Tournament of Doom** Rounds 1–2 (`JOKER'S LAUGH FACTORY`) |
| [chunk_18.md](raw-logs/chunk_18.md) | `02:47:30 – 02:53:36` | **Full Battle #30 Final Boss vs. Slade (`LVL 20`, `175` HP)**, Slade `RARE+` unlock, rocket-chair escape ending cutscene, lawsuit dropped, post-game `50% OFF` Toyman's flash sale |
