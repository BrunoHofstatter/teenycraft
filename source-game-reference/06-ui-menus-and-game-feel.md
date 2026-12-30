# Teeny Titans 2 (Teen Titans Go! Figure) — UI, Menus & Game Feel Reference

> **Scope:** Pure observational synthesis of UI layouts, onboarding/tutorials, menus, screen transitions, comic-book combat "juice", audio/VO patterns, comedy tone, and interactive world details across the entire playthrough (`ORIG 00:00:00` – `ORIG 02:53:36`, Chunks 01–18). All timestamps cite original video time (`[ORIG HH:MM:SS]`).

---

## 1. Onboarding, Title Screen & Permanent Choices

### Boot Sequence & Title Screen
- **Splash Bumpers:** Black fade-in → animated checkered **Cartoon Network** (`CN`) logo bumper with jingle → **Grumpyface** developer logo `[ORIG 00:00:00 – 00:00:10]`.
- **Live 3D City Flyover Backdrop:** The title screen floats directly over a live overhead isometric camera panning across the game world:
  - *Initial launch:* Sunny **Jump City** residential streets, sidewalks, red fire hydrant, trees/hills, and a gold-trimmed storefront with a yellow flame prop `[ORIG 00:00:22]`.
  - *Later reload:* Rainy **Gotham City**, flying over floating bridge coins and **Solomon Grundy** standing inside a wrought-iron fenced cemetery with a purple-star mission icon overhead `[ORIG 00:48:16 – 00:48:25]`.
- **Title Logo & Branding:**
  - Main title reads **`TEEN TITANS GO! FIGURE!`** topped by a circular **`DC`** badge, with a **black silhouette of Robin** posed inside the `O` of `GO!` `[ORIG 00:00:22]`.
  - Behind the logo runs a continuously scrolling purple ribbon/ticker tape repeating **`TEENY TITANS 2`** `[ORIG 00:00:22]`, `[ORIG 00:48:16]`.
  - Upbeat synth-rock theme plays while Robin delivers a fourth-wall-breaking VO reacting in surprise to getting a sequel `[ORIG 00:00:22 – 00:00:28]`.
- **Title Screen Controls & Toasts:**
  - Center **`GO!`** button with thick white border whose interior fill rapidly cycles **cyan → green → red** `[ORIG 00:00:22]`, `[ORIG 00:48:16]`. *(Note: during a brief mid-run reload at `[ORIG 00:23:48]`, a green `GO!` button with an `"R"` icon and a Google Play / Game Center `Welcome back, GAMEPLAYBOX` toast also appeared.)*
  - Bottom-left: white **Settings** button featuring two purple gears `[ORIG 00:00:22]`, `[ORIG 00:48:16]`.
  - Top-right: **`PRIVACY POLICY`** link/purple button `[ORIG 00:00:22]`, `[ORIG 00:23:48]`, `[ORIG 00:48:16]`.
  - Bottom-right (observed on later reload): purple **filmstrip/video** icon `[ORIG 00:48:16]`.
- **`GO!` Launch Flourish:** Tapping **`GO!`** blasts the title logo apart while the tiny black Robin silhouette leaps/dives straight out of the `O` onto a rooftop or down into the 3D city `[ORIG 00:00:28 – 00:00:32]`, `[ORIG 00:48:25 – 00:48:27]`. On the Gotham reload, the camera dynamically swoops past **`ACE CHEMICAL`** (three smokestacks, glowing green sign, yellow taxi, barricades) and lands seamlessly on Robin outside the Iceberg Lounge `[ORIG 00:48:26 – 00:48:27]`.

### Permanent Protagonist Selection: `CHOOSE YOUR TITAN`
- **Setting:** Inside the descending **Titans Tower elevator** accompanied by smooth jazzy elevator music `[ORIG 00:03:52 – 00:04:01]`.
  - Elevator walls are plastered with cartoon stickers: a pink unicorn/creature, skull, green crocodile, gold stars, and blue dots.
  - All five Titans stand packed together in awkward silence while Robin clears his throat and Beast Boy sighs.
- **Selection UI:** A yellow header drops in reading **`CHOOSE YOUR TITAN`** (`TITAN` in cyan). All five standing Titans — **Starfire, Cyborg, Beast Boy, Robin, Raven** — are directly tappable on screen `[ORIG 00:04:01 – 00:04:05]`.
- **Confirmation Modal:** Tapping a Titan opens a cyan-bordered modal `[ORIG 00:04:06 – 00:04:11]`:
  - Top-left pink circular **`X`** close button; header shows the Titan's portrait + name in pink (`ROBIN`).
  - Body text: **`ARE YOU SURE? THIS CHOICE CANNOT BE UNDONE LATER. (NO PRESSURE!)`**.
  - Two buttons: Green **`YES!`** and Red **`NAH...`**.
  - Selecting Robin triggers a confident voiced line claiming he is the obvious choice; tapping **`YES!`** triggers the spinning Robin `"R"` wipe into Jump City `[ORIG 00:04:11 – 00:04:15]`.

### Step-by-Step Guided Tutorials & Hand Cursors
The game introduces mechanics progressively using **giant green cartoon pointing-hand cursors**, **yellow/white tutorial speech bubbles anchored to HUD elements**, and temporary battle pauses:

| Tutorial Milestone | Trigger Point | Visual Prompts & Guided Steps | Citation |
| :--- | :--- | :--- | :--- |
| **1. First Battle: Damage Numbers & Press-and-Hold** | Battle #1 vs. The Hooded Hood | Initially shows only 1 ability (`Birdarang`, badge `9`). Pauses with white speech bubble pointing to `(9)`: *"This number shows the damage your attack will inflict"*. Then unlocks full 3-slot bar and places a giant green cartoon finger holding Slot 1 (`Heroic Pose`): *"To learn about abilities, press and hold on them"*, opening a purple-bordered tooltip card. | `[ORIG 00:01:06 – 00:01:28]` |
| **2. First Overworld Walk & Toy Store Entry** | Spawning on Jump City `GO!` pad | Giant green pointing finger demonstrates tap-to-move; floating white edge badge with green shopping cart guides player to `Teeny R Us`, where a bouncing green pointer hand hovers over the roof above a glowing green sidewalk entry pad. | `[ORIG 00:04:22 – 00:04:35]` |
| **3. First Shop: Pegboard Rummaging** | Entering `Teeny R Us` | Green pointer hand demonstrates swiping/panning horizontally across the pegboard. Top banner prompts **`Find a RADICAL ROBIN Figure!`**. Flicking front boxes off pegs uncovers stacked boxes behind them until Radical Robin is uncovered and unboxed free of charge. | `[ORIG 00:04:44 – 00:05:21]` |
| **4. First Tofu Pickup** | Battle #2 vs. Beast Boy | First hit knocks out 2 gold coins + a white `?` Tofu block. Battle pauses with white speech bubble pointing at the tofu: **`"Tap to pick up Tofu!"`**, demonstrating the overhead slot-machine roulette bubble. | `[ORIG 00:06:20 – 00:06:28]` |
| **5. First Map Tutorial (Toy Stores & Waypoints)** | After Battle #2 (`FIND ANOTHER TOY STORE!`) | Yellow arrow points to top-right magnifying glass: **`"Tap to view the Map"`** → **`"This map shows where to find toy stores!"`** → green Robin-gloved cursor points at Toyman's cart icon: **`"Tap a location to set a marker!"`** (locks 4 pulsing orange triangles) → **`"Tap to close map!"`** → returns to street with banner **`"Follow your marker to glory!"`**. | `[ORIG 00:07:42 – 00:07:50]` |
| **6. Second Map Tutorial (Cities, Shops & Side Missions)** | After Bush Stranger cutscene outside Toyman's | Prompts `"Tap to view the Map"`, then auto-pans highlighting: (1) `"The map shows important destinations."` (green Gotham Bat-sign & Metropolis `S`-shield highway icons), (2) `"..and stores, where you can buy more figs!"`, (3) `"...and where you can find side missions!"` (purple star icons). | `[ORIG 00:09:31 – 00:09:42]` |
| **7. First Modchip Tutorial** | Picking up hidden `Curse Chip` behind a Gotham building | 3-box purple-outlined tutorial explains: (1) Modchips go straight to **Titans Tower**, (2) they can only be equipped on figures at **Level 5 or higher**, and (3) points directly to the top-right cyan **`T`** button to visit Titans Tower once leveled up. | `[ORIG 00:28:25 – 00:28:31]` |
| **8. First Accessory Tutorial (Tower, Shelf & Charging)** | Receiving `Birdarang` from Dr. Light's top hat | Three-stage guidance: (1) Speech bubble points to top-right `T` button → guides player into `ACCESSORIES` → `EQUIP` into the 6-slot `MY ACCESSORIES` bar + notes drag-and-drop `[ORIG 00:36:53 – 00:37:15]`; (2) Pre-battle Battle #6 prompts `"Open the Accessory Shelf to Equip an Accessory!"` pointing to gold `A!` button `[ORIG 00:40:43]`; (3) In-battle pauses pointing at `0%` Birdarang: *"Collecting batteries and using abilities charges up your Accessory!"* `[ORIG 00:41:13]`. | `[ORIG 00:36:53 – 00:41:15]` |
| **9. First Ability Customization Tutorial** | Returning to Wayne Manor after Raven/Cyborg hit Level 10 | Arrow points to top-right `T` button: **"Go to the Tower to customize your figure!"** → **"Time to customize your abilities!"** → guides taps through `MY COLLECTION` → `RAVEN` → `CUSTOM` (`Level 10 figures can customize their ability placement!`) → **"Drag your abilities to these slots to reorder them!"**. | `[ORIG 01:22:02 – 01:22:32]` |
| **10. Manhole Fast-Travel Tutorial** | Stepping near street manholes (Wayne Manor gate & Metropolis) | Cream/gold or yellow top-center tooltip banner appears: **`Tap any manhole to warp!`** (in Metropolis accompanied by a cartoon pointing hand tapping a glowing blue-green concentric manhole icon; also re-triggered as a large purple tooltip when canceling a manhole warp map). | `[ORIG 01:08:33]`, `[ORIG 01:45:39]`, `[ORIG 02:00:35]` |

---

## 2. Overworld HUD, Navigation & Camera Polish

### Core Overworld HUD Elements
- **Top-Left:**
  - White **Pause** button (`||`) `[ORIG 00:04:16]`, `[ORIG 00:07:31]`, `[ORIG 01:23:02]`.
  - Contextual compass / green-ringed red arrow bubble when actively tracking a pinned story mission `[ORIG 01:45:33]`.
  - *(Note: On certain HUD states/screens, a coin counter or T-Communicator alert banner appears top-left, e.g., `[ORIG 00:22:54]`, `[ORIG 01:06:40]`.)*
- **Top-Right:**
  - **Magnifying Glass (City Map)** button — zooms out into overhead bird's-eye city view (hidden while indoors; can display pink unread badges like `3` or `17` in late-game captures) `[ORIG 00:07:42]`, `[ORIG 01:44:59]`, `[ORIG 02:37:07]`.
  - **Cyan/Blue `T` (Titans Tower / T-Pad)** button — unlocks after the first shop purchase / Bush Stranger cutscene `[ORIG 00:09:26]`, displaying pink/red circular numeric notification badges counting unread figures, awards, or Tower tutorials (seen up to `18`) `[ORIG 00:22:53]`, `[ORIG 01:22:02]`, `[ORIG 02:53:26]`.
  - **Gold Coin Counter** — displays embossed Robin-profile gold coin icon + live balance `[ORIG 00:07:31]`, `[ORIG 00:28:11]`, `[ORIG 02:53:26]`.
  - **Contextual Inter-City Travel Button** — near a city border exit, a circular white button bearing the destination highway sign (e.g., green Superman `S` shield) appears underneath the coin counter and vanishes once Robin walks away `[ORIG 01:44:59]`, `[ORIG 02:10:22]`.
- **Bottom-Left (Collapsible Pinned Mission Tracker):**
  - Purple ribbon displaying a white pushpin icon, bold arc/chapter title (e.g., `WHERE TO, BOO?`, `BRIGHT IDEA PT. 2`, `QUIET ON THE SET`), and active objective text `[ORIG 00:07:35]`, `[ORIG 01:04:16]`, `[ORIG 02:14:39]`.
  - Collapses down into a compact orange/red-framed square button with an upward arrow (`▲`) that also toggles the bottom News Ticker `[ORIG 00:24:02]`, `[ORIG 02:15:10]`.
- **Bottom-Right (Multi-Mode Circular T-Communicator / Mission / Day-Night Wheel):**
  - Segmented yellow/gold circular bezel with **3–4 colored mode indicator dots** along its left rim (green, blue, orange, purple) and a **top-left antenna/beacon bulb** that pulses/flashes in the color of pending alerts (purple with signal squiggles/siren SFX for new missions; blinking green for unread inbox messages) `[ORIG 00:07:35]`, `[ORIG 00:37:20]`, `[ORIG 01:17:47]`, `[ORIG 01:46:30]`, `[ORIG 02:12:10]`.
  - Rotates between three primary dial modes:
    1. **Purple Mission Mode:** Displays purple star + total active mission count (`1 MISSION` up to `8 MISSIONS`), or **`1 REWARD`** when a completed mission is ready to collect `[ORIG 00:07:35]`, `[ORIG 00:19:44]`, `[ORIG 02:37:12]`.
    2. **Day/Night Celestial Clock Mode:** Split orange/blue sunny sky vs. starry purple night sky (separated by a lightning bolt/boundary needle) tracking current time of day `[ORIG 00:11:42]`, `[ORIG 00:47:50]`, `[ORIG 02:53:26]`.
    3. **Green Envelope (Messages/Mail) Mode:** Displays green envelope with red unread badge (e.g., `2`, `3`) `[ORIG 00:37:20]`, `[ORIG 01:46:30]`, `[ORIG 02:37:07]`.
- **Bottom-Center Scrolling News Ticker:**
  - Light-blue horizontal scrolling strip along the bottom edge.
  - **Idle Humor Text:** **`NOPE, NOTHIN' GOING ON RIGHT NOW.`** `[ORIG 00:24:02]`, `[ORIG 00:24:47]`, `[ORIG 02:03:31]`, `[ORIG 02:53:27]`. *(Also observed flashing briefly as `NOPE, NOTHIN' GOING...` / `NOPE, NOTHIN' G...` when rummaging an empty dumpster `[ORIG 00:12:00]`, dismissing certain popups `[ORIG 01:08:55]`, `[ORIG 01:16:06]`, or during a momentary empty Story Mission refresh `[ORIG 02:12:05]`.)*
  - **Dynamic `BREAKING NEWS!` / `THIS JUST IN!` Sales:** Triggered with a news chime and `"Breaking news!"` voiceover, switching to bold yellow headers and red emphasis text, sometimes paired with a top-center yellow/blue countdown badge (e.g., `00:50` → `00:49`) `[ORIG 01:07:42 – 01:07:45]`:
    - `BREAKING NEWS! 50% OFF SALE @ ...` / `THIS JUST IN! 25% OFF...` `[ORIG 01:07:42]`
    - `THIS JUST IN! 25% OFF ON ALL FIGS AT BIZARRO COMICS! LIM...` `[ORIG 02:10:00 – 02:10:05]`
    - `BREAKING NEWS! 50 % OFF ON ALL FIGS AT TOYMAN'S TOYS! LIMITED TIME ONLY! OH MY!!` `[ORIG 02:53:28 – 02:53:36]`

### Navigation, Map View & Camera Polish
- **Auto-Transparent Foreground Occlusion:** Tall foreground buildings and skyscrapers in Jump City and Metropolis smoothly fade **semi-transparent** whenever Robin walks behind them so the player avatar is never lost from view `[ORIG 00:04:25]`, `[ORIG 00:07:53]`, `[ORIG 02:01:34 – 02:01:36]`, `[ORIG 02:09:58]`.
- **Tap-to-Move Marker:** Tapping on an overworld street drops a downward-pointing yellow triangle destination indicator directly on the asphalt `[ORIG 02:15:09]`.
- **Map View & Custom Waypoint Pinning:**
  - Opening the map zooms out to a full-color overhead view with a city skyline banner at top (`JUMP CITY`, `GOTHAM CITY`, etc.) and converts Robin into a flat Robin-head map pin `[ORIG 00:27:05]`, `[ORIG 00:47:44]`, `[ORIG 02:12:08]`.
  - **Locked Zones:** Unentered restricted zones (such as the **Movie Lot** prior to bribing the gate guard) are blanketed in fluffy white/cyan **fog-of-war clouds** on the map `[ORIG 02:12:08]`.
  - **Pinning:** Tapping any POI icon OR any arbitrary street coordinate locks **four spinning orange converging triangles** onto that spot (or drops a custom red/yellow pin) `[ORIG 00:07:45]`, `[ORIG 00:11:38]`, `[ORIG 02:00:55]`. Tapping `?` on a Mission Card auto-pans the map straight to the objective and drops a bouncing **green-ringed red downward arrow** `[ORIG 00:29:13]`, `[ORIG 01:04:16]`.
  - **Physical Map Closing Animation:** Closing the map animates Robin physically holding his pink/red Titan Pad phone in his hands on the street `[ORIG 00:27:21]`.
  - **Manhole Warp Overlay:** Stepping near a street manhole pops its lid open; tapping it opens the overhead map with clickable **`WARP`** buttons over discovered manholes `[ORIG 00:19:42]`, `[ORIG 02:00:35]`, `[ORIG 02:01:46 – 02:01:56]`.
- **Directional Off-Screen Edge Bubbles:** White circular speech-bubble pointers hug the viewport edges to point toward tracked waypoints and nearby POIs:
  - **Green Shopping Cart:** Toy/Figure Shops `[ORIG 00:04:28]`, `[ORIG 02:53:26]`
  - **Pink `VS!` Bubble:** Overworld Challengers / Tournament Hosts `[ORIG 00:31:00]`, `[ORIG 02:15:13]`
  - **Purple Star:** Side Mission Givers / Notice Boards `[ORIG 01:23:18]`, `[ORIG 02:53:26]`
  - **White/Purple Concentric Rings:** Sewer / Titans `T` Manhole Warp Points `[ORIG 00:28:48]`, `[ORIG 02:09:56]`
  - **Purple Bed (`Zzz`):** Nap Benches / Nap Hotel `[ORIG 01:05:38]`
  - **Highway Destination Icons:** Green Bat-symbol sign (Gotham) / Green Superman `S`-shield (Metropolis) `[ORIG 00:24:17]`, `[ORIG 00:27:21]`
  - **Character Portrait Bubbles:** Special/named NPCs (e.g., Rainbow Raider, Taxi Chauffeur) `[ORIG 00:38:00]`, `[ORIG 02:00:35]`
  - **Red/Yellow Waypoint Arrow:** Active pinned story mission or custom map pin `[ORIG 00:47:55]`, `[ORIG 02:00:58]`
- **Zone / Area Arrival Banners:** Entering a new city or major interior slides a stylized skyline title ribbon onto the screen edge: `JUMP CITY` (pink), `GOTHAM CITY` (blue with miniature Bat-Signal light cone), `GCPD ROOFTOP`, `WAYNE MANOR` (dark-blue manor silhouette), `METROPOLIS` (cyan skyline), and `MOVIE LOT` (pink soundstages & palm trees) `[ORIG 00:37:18]`, `[ORIG 01:04:28]`, `[ORIG 01:09:05]`, `[ORIG 02:00:24]`, `[ORIG 02:14:41]`.

### Overhead Icons, Door Pads & Split Interaction Prompts
- **Overhead NPC Markers:** Floating **`VS!`** bubbles (challengers), **purple stars** (side mission givers), and **pink story stars** (active story beats inside interiors like Wayne Manor) `[ORIG 00:09:45]`, `[ORIG 00:10:51]`, `[ORIG 01:09:50]`.
- **Doorway Pads & Quest Sparkles:**
  - Enterable doorways feature a **glowing green circular pad** on the ground (Control Freak's tech shop uses a **glowing blue door pad** `[ORIG 00:20:21]`); locked/closed shops (such as the shuttered `"TOYS"` store or nighttime `KRYPTO'S`) display a **red circular door pad** `[ORIG 00:07:16]`, `[ORIG 01:47:52]`.
  - Interactive quest objects (the repaired Bat-Signal, Wayne Manor's toilet, the Closed Movie Set doors, park benches) emit **bright white four-point sparkles** `[ORIG 01:05:07]`, `[ORIG 01:10:13]`, `[ORIG 02:00:48]`, `[ORIG 02:14:58]`.
- **Split NPC Interaction Bars:**
  - Dual-role NPCs display a bottom interaction bar with a top-left purple **Exit Door** button and two side-by-side action buttons so players can skip straight to combat or talk first:
    - **`CHAT`** (purple button, badged with a purple star if a mission awaits; green in Gordon's daytime radial menu `[ORIG 01:04:31]`) vs. **`VS! BATTLE!`** (pink/red button) `[ORIG 00:10:55]`, `[ORIG 00:16:20]`, `[ORIG 00:29:06]`.
    - **High-Level Challenger Warning:** Strong optional bosses stamp a **red-ringed black skull badge** with a level warning onto `VS! BATTLE!` — observed on **Talon Agent (`LVL 5`)** `[ORIG 00:40:32]`, **Commissioner Gordon (`LVL 7`)** `[ORIG 00:29:06]`, and **Batman (`LVL 20`)** `[ORIG 01:17:51]`.
    - **Tournament Hosts:** Replace the battle button with an orange/gold **Tournament Trophy** button (golden chalice on a red ribbon) next to `CHAT` — seen on **Workout Alfred** `[ORIG 01:23:35]` and **Booster Gold** (where both buttons start greyed-out during intro banter and illuminate bright once signed up) `[ORIG 02:15:22 – 02:16:02]`.

---

## 3. Core Menus & Collection UI

### Titans Tower / T-Pad Management Hub
- Tapping the top-right **`T`** button transitions into **Robin's blue-tinted Titans Tower bedroom** (featuring Robin's bed, padlocked wooden trunk, bedside lamp & framed photo, stacked books, `"BAM POW"` Batman poster, `"WAYNE"` silhouette poster, owl sketch, pinned comic clippings, and a Birdarang stuck in the wall) `[ORIG 00:22:54]`, `[ORIG 00:36:56]`, `[ORIG 01:22:05]`.
- **Right-Side Navigation Tabs (4) + Bottom-Right Button:**
  1. **`MY COLLECTION`** — active squad & figure storage `[ORIG 00:22:54]`
  2. **`ACCESSORIES`** (shorts icon) — Battle Accessory loadout `[ORIG 00:36:56]`, `[ORIG 01:22:48]`
  3. **`FIG WIKI`** (book icon) — collection catalog `[ORIG 00:22:54]`, `[ORIG 01:22:48]`
  4. **`AWARDS`** (trophy icon, displays pink unread badge counts like `1`) `[ORIG 00:22:54]`
  - Bottom-right: orange **Shopping Cart** button `[ORIG 00:36:56]`, `[ORIG 01:22:48]`.

### `MY COLLECTION`, `MY SQUAD` & Figure Detail Cards
- **6-Slot `MY SQUAD` Cap:** Top bar holds up to **6 active squad figures** (badged **`E`** in the collection grid). Attempting to tap `ADD TO SQUAD` on a 7th figure pops up a warning modal: **`YOUR SQUAD IS FULL! TRY UNEQUIPPING ONE OF YOUR FIGURES!`** `[ORIG 00:23:10]`.
- **Collection Storage Grid & Filters:**
  - Paged **3×3 grid** with page-indicator dots (`○ ●`) below `MY SQUAD` `[ORIG 00:22:54]`, `[ORIG 00:26:40]`.
  - Newly acquired / unviewed figures carry a red **`!`** badge (which feeds the unread badge count on the overworld `T` button until inspected) `[ORIG 01:22:48 – 01:23:01]`.
  - Category tabs: **`ALL`** and **`CLASS`** `[ORIG 01:22:48]`.
  - Sort filters: **`NEW!`**, **`LVL`**, and **`FAVES`** `[ORIG 00:26:40]`, `[ORIG 01:22:48]`.
- **Figure Detail Screen:**
  - **Interactive 3D Turntable:** Player can drag to spin the figure 360° on its pedestal `[ORIG 01:22:37]`.
  - **Stats & Ability Slots:** Shows `HP`, `POWER`, `DODGE`, `LUCK`, class emblem, and 3 ability slots (Level 1–2 figures show locked slots — usually Slot 3, though **Beast Boy** at LVL 2 uniquely had **Slot 1 locked** and Slots 2–3 unlocked `[ORIG 00:26:52]`).
  - **Level-Gated Top Feature Tabs:**
    - **`CUSTOM`** (crossed hammer & wrench) — shows **`UNLOCKS AT LEVEL 10`** until Lv 10 `[ORIG 00:23:05]`, `[ORIG 01:22:52]`.
    - **`ENHANCE`** (pink Silkie head icon) — shows **`UNLOCKS AT LEVEL 5`** until Lv 5 `[ORIG 00:23:05]`, `[ORIG 01:22:52]`.
    - **`MODCHIP`** (cyan `M` chip icon) — shows **`UNLOCKS AT LEVEL 5`** until Lv 5; opens **`MOD THAT BOD! / CHOOSE MOD CHIP`** grid `[ORIG 01:22:44]`.
  - **Mod Chip Status Banner:** Displays either **`NO MOD CHIP INSTALLED!`** or a pink banner naming the installed chip and its effect (e.g., `Curse Chip`) `[ORIG 00:23:05]`, `[ORIG 01:22:37]`.
  - **Bottom 4 Action Icons:** Heart (Favorite), Magnifying Glass (Inspect), Paintbrush (Repaint), Trash Can (Recycle/Delete) `[ORIG 00:23:05]`, `[ORIG 01:22:37]`.
- **Ability Customization Screen (`CUSTOMIZE ABILITIES`):**
  - Displays top row of current abilities and 3 lower drag-and-drop slots, a **`FACTORY RESET`** button, and an orange confirm button costing **`250` coins** `[ORIG 01:22:14 – 01:22:32]`.
  - Dragging moves dynamically previews rescaled stats: moving a Slot 3 move (`Black Hole`, `20` dmg) down to Slot 2 or Slot 1 reduces damage (`11` / `5`) and displays red **`DURATION ↓`**; moving a Slot 1 status move (`3-Skulls Curse`) up to Slot 3 displays green **`DURATION ↑`** `[ORIG 01:22:18 – 01:22:30]`.

### Accessory Shelf (`MY ACCESSORIES` & Pre-Battle Drawer)
- **Tower Management (`ACCESSORIES` tab):** Top grid of owned Accessories above a golden 6-slot **`MY ACCESSORIES`** loadout bar. Tapping an item opens its 3D rotating detail view with a downward yellow **`EQUIP`** arrow (which flips to upward **`UNEQUIP`** once slotted); items can also be dragged directly onto the bar `[ORIG 00:36:56 – 00:37:12]`.
- **Pre-Battle Accessory Drawer:** Accessed from the left-edge golden diamond **`A`** button (wearing a pink/purple **`!`** badge whenever a new accessory is unlocked) `[ORIG 00:40:43]`, `[ORIG 01:49:38]`, `[ORIG 02:48:31]`.
  - Slides out a horizontal 6-slot gold tray. Tapping an accessory displays its effect tooltip (e.g., `TITAN COIN`, `GREEN LANTERN BATTERY`) `[ORIG 02:48:31 – 02:48:50]`.
  - During tournaments, displays a prominent rule warning: **`EACH ACCESSORY CAN ONLY BE USED ONCE PER TOURNAMENT`**, and greys out previously used accessories for the remainder of the bracket `[ORIG 00:48:50]`, `[ORIG 00:50:19]`, `[ORIG 02:48:31]`.

### Pre-Battle Clamshell Console (`Teeny Pad` / Battle Case)
- Styled as a 3D pink/red clamshell handheld console featuring a **`T`** emblem clasp, Batman emblem decal on the front-left corner, orange/red left joystick, two right face buttons, and three circular white figure pads `[ORIG 00:05:57]`, `[ORIG 00:31:41]`, `[ORIG 01:18:02]`.
- **Inner Lid Screen:** Displays the **6-Class Type Advantage Wheel** (clockwise beat order: **Cute → Dark Arts → Super → Tech → Martial Arts → Beast/Wild → Cute**), switching to three animated pixel-art cyan downward arrows over open pads whenever the player drags a figure `[ORIG 00:06:00]`, `[ORIG 00:31:51]`, `[ORIG 00:48:55]`.
- **Drag-and-Drop Stat Inspection:** Dragging a figure in pre-battle pops up a cyan-bordered stat & Mod Chip tooltip card showing `HP`, `Power`, `Dodge`, `Luck`, ability icons, and installed chip `[ORIG 01:51:01 – 01:51:09]`.
- **Team Synergy Starbursts:** Placing matching Titans pops comic starburst badges + red heart bonuses directly over qualifying figures: **`BBRae!`** (`+3 ♥` for Raven + Beast Boy), **`Bumgorf!`** (`+7 ♥` for Starfire + Silkie), **`Titans!`** (`+3 ♥` for 2 Titans, upgrading to **`+5 ♥`** for 3 Titans — replacing 2-figure synergies) `[ORIG 00:31:52]`, `[ORIG 01:36:50]`, `[ORIG 02:31:35]`.
- **Persistent Tournament Squad State:** Bottom `MY SQUAD` bar color-codes HP (`green` = full, `yellow/orange` = damaged, `red` + pulsing red heart icon = critical), stamps KO'd figures with a large unselectable **red `X`**, and marks repainted figures with a small colored swatch dot `[ORIG 00:40:55]`, `[ORIG 01:36:44]`, `[ORIG 02:26:52]`.
- **`GO!` Button:** Dimmed until at least 1 figure is placed on a pad, then illuminates vibrant green `[ORIG 00:31:47]`, `[ORIG 00:59:25]`.

### Shop, Repaint Shop & Unboxing UI
- **Figure Shops (`Teeny R Us`, `Toyman`, `Control Freak`, `W TOYS`, `FALAFEL!`):**
  - First-person view over a wire shopping cart with red handle grips, top-left purple **Exit Door** + green circular **Restock/Refresh (`↻`)** button, top-right coin counter, and scrollable pegboards/shelves `[ORIG 00:08:06]`, `[ORIG 00:25:48]`, `[ORIG 00:46:02]`, `[ORIG 01:08:10]`.
  - **Peg-Stack Peeking & Flicking:** Multiple boxes hang deep on every peg; players can tilt or physically flick front boxes off pegs to reveal rarer/higher-level figures behind them. Tapping the green **`↻`** button restores all flicked pegs AND empties the cart with a full coin refund `[ORIG 00:08:14]`, `[ORIG 00:25:48]`, `[ORIG 00:46:12]`.
  - **Flipped Blister Cards:** Tapping/flipping a boxed figure reveals its 4 rolled base stats (`Health`, `Power`, `Dodge`, `Luck`) and 3 ability icons on the card back — notably showing that identical-level copies can roll different base stats (e.g., two LVL 2 Ravens rolled `19/9/5/7` vs. `19/10/5/4`) `[ORIG 00:46:16 – 00:47:11]`, `[ORIG 02:12:59]`, `[ORIG 02:13:40]`.
  - **Cart Limits & Warnings:** Placing an item in the cart deducts coins immediately (removing it refunds immediately). Strictly capped at **5 figures per checkout** — dragging a 6th triggers a buzz SFX and **`THAT'S ONE FULL CART!`** `[ORIG 02:12:52]`. Trying to add an unaffordable item flashes red **`NOT ENOUGH LOOSE CHANGE!`** `[ORIG 00:22:08]`, `[ORIG 00:47:11]`.
  - **Mint-In-Box Mission Intercept (`HOLD IT!`):** When an active mission requires boxed figures (`BUY ANY 10 FIGS`), checkout interrupts each figure with **`HOLD IT! YOU HAVE AN ACTIVE MISSION THAT NEEDS THIS FIGURE MINT IN BOX!`** offering red **`OPEN FOR MYSELF!`** vs. green **`GIVE TO MISSION`** `[ORIG 02:12:25 – 02:13:48]`.
  - **`RECEIPT` Screen:** Following unboxing (`NEW FIGURE DISCOVERED! X/100` with bottom-right green `>>` fast-forward button), a jagged white paper **`RECEIPT`** lists purchased figures + levels above **`ALL FIGURES SHIPPED TO TITANS TOWER`**, with quick-jump buttons for the blue **`T`** menu (displaying the new unread count badge) or green Shopping Cart `[ORIG 00:08:35]`, `[ORIG 00:26:37]`, `[ORIG 00:47:30]`, `[ORIG 01:08:07]`.
- **Rainbow Raider's Repaint Shop (`ORIG 00:38:40 – 00:39:45`):**
  - Offers **`SURPRISE REPAINT`** (`5` Repaint Tokens — random repaint for any owned figure, including Limited Editions) and **`CHOOSE FIGURE`** (cardboard spray-paint booth with a 6-figure bottom tray and 2×3 swatch grid: Slot 1 = `🚫` Default, Slots 2–6 = priced swatches or gold-framed padlocked Limited Editions).
  - Every swatch — including locked Limited Editions — can be previewed live via four corner spray nozzles blasting colored smoke clouds. Purchased swatches gain a green checkmark, equipped swatches show a cyan **`E`**, and purchase triggers **`LOOK AT DEM COLORS!`** on an orange sunburst.

### T-Communicator Inbox, Mission List & Awards Popups
- **T-Communicator Inbox UI:** Retro glowing green CRT pixel-font screen with `X NEW MESSAGES` header, left/right paging arrows, vertical scrollbar, and close `X` `[ORIG 00:37:22 – 00:37:38]`, `[ORIG 01:06:48 – 01:07:02]`, `[ORIG 02:37:10 – 02:37:20]`.
  - Observed messages: **The Brain's** ominous mandatory birthday party invitation; **Roy G. Bivolo (Rainbow Raider)** grand opening flyer offering `5` free "Rainbow Coins"; **Prince Scamiand'r of Tamaran** scam email asking for `500` coins to `"get strated"`; and **The Teeny Company's** `"HELLO AGAIN, YOUNG CONSUMER!"` loyalty prize notice (which dynamically spawns the `CHECK THE MAILBOX OUTSIDE TITANS TOWER` mission on read).
- **Mission List Popup:**
  - Purple modal window separating **`STORY MISSION:`** (top, highlighted in pink/magenta with white pushpin, `CITY` emblem badge [`J`, Bat, Superman `S`, or `any`], coin/token reward, `?` map-locator button, and red/yellow **`new!`** burst) from **`SIDE MISSIONS:`** (below, city-filtered, displaying progress counters like `0/2`, `2/2` green checkmark + orange **`COLLECT!`** button when ready) `[ORIG 00:07:31]`, `[ORIG 00:19:45]`, `[ORIG 01:07:02]`, `[ORIG 02:02:25]`.
  - Live overworld/battle mission progress and completions slide in as **top-right purple toast banners** (e.g., `VS! 1/2`, `3/6 COLLECT 6 EASTER EGGS`, and white checkmark + gold/orange **`COMPLETE!`**) `[ORIG 00:08:25]`, `[ORIG 00:15:32]`, `[ORIG 01:47:56]`.
- **Awards / Achievements Popups:**
  - Slide down from the top of the screen as **cyan notification banners** with a circular badge icon, bold title, and unlock criterion, incrementing the pink badge on the Tower's **`AWARDS`** tab:
    - **`JUST LIKE OLD TIMES`** — *Collect 6 unique figures* `[ORIG 00:22:23]`
    - **`HUE DID IT!`** — *Repaint a figure at the Rainbow Raider Repaint Shop* `[ORIG 00:39:36]`
    - **`TEENY TINKERING`** — *Customize a figure's moveset in the Tower* `[ORIG 01:22:33]`
    - **`WAYNE'S WORKOUT`** — *Complete Alfred's training course at Wayne Manor* `[ORIG 01:44:31]`

### Tournament Ladders, Roulettes & Level-Up Screens
- **Tournament Ladder Screens:** Full-screen illustrated vertical climbs matching each venue (Iceberg Lounge rink, Wayne Manor boxing gym, Hawkgirl's giant tree & nest, Booster Gold's Hollywood trailer lot, Slade's transforming Law Office tower), flanked by themed golden trophies. Defeated rungs darken and get slammed with a thick **red `X`**; claimed `?` Mystery Tofu nodes turn into **purple star tiles**; mystery finalists hide behind a black `?` silhouette until reached; top-left purple **Exit Door** allows forfeiting, and bottom-right green **`▶`** starts the next match `[ORIG 00:48:34]`, `[ORIG 01:23:55]`, `[ORIG 01:49:16]`, `[ORIG 02:16:32]`, `[ORIG 02:41:17]`.
- **Battle Modifier Roulette:** Triggered on rungs carrying a pink/purple `?` diamond badge; opens a hot-pink striped horizontal banner spinning through modifier diamond icons before docking the winning modifier on the right edge of Team Select `[ORIG 00:50:08]`, `[ORIG 01:27:50]`, `[ORIG 01:50:53]`, `[ORIG 01:52:53]`, `[ORIG 02:19:35]`, `[ORIG 02:41:29]`.
- **Mystery Tofu Roulette:** Triggered on ladder `?` boxes; opens an orange-striped banner cycling through tofu types (Heal, Team Heal, Spicy, Revive) with slot-machine beeps, then slides up the `MY SQUAD` tray with ascending chime ticks while HP heals (or bouncing pointer arrows to pick a revive/single-heal target) `[ORIG 00:53:38]`, `[ORIG 00:58:42]`, `[ORIG 01:40:08]`, `[ORIG 01:55:53]`.
- **Post-Battle Victory & Level-Up Upgrade Screens:**
  - `VICTORY!` ribbon + orbiting arena camera + **2-row XP panel** (top row = active 3 fighters; bottom row = 3 reserve squad figures earning 20% passive XP; `LEVEL UP!` shoots a vertical cyan-white light pillar behind portraits) + exploding giant gold coin medallion pouring into the wallet `[ORIG 00:06:46]`, `[ORIG 00:35:38]`, `[ORIG 01:02:03]`, `[ORIG 01:55:19]`.
  - **Upgrade Screen:** Hot-pink background with diagonal scrolling **`UPGRADE`** wallpaper, rotating 3D figure on a base over a cyan starburst, and:
    - *Standard levels:* **3 orange stat cards** (`HEALTH +10`, `POWER +1`, `DODGE +3`, `LUCK +3`) with downward pink arrow tabs and current stat readouts underneath `[ORIG 00:06:55]`, `[ORIG 01:55:26]`.
    - *Level 3:* Single red-orange **3rd Ability Unlock card** `[ORIG 00:15:48]`, `[ORIG 00:19:25]`.
    - *Level 5:* Single orange-striped **`FIGURE CUSTOMIZATION`** milestone card (cyan `M` chip + pink Silkie icon) `[ORIG 00:35:47]`, `[ORIG 00:45:14]`.
    - *Level 10:* Single orange **`ABILITY CUSTOMIZATION`** milestone card (crossed hammer & wrench) `[ORIG 01:21:10]`.

---

## 4. Screen Transitions, Cutscenes & Comic-Book "Juice"

### Signature Transitions & Full-Screen Splash Cards
- **Robin `"R"` Radial Shutter Wipe:** The universal scene transition between overworld, shops, Tower, tournament brackets, and battles. Two red comic-burst panels bearing Robin's green-ringed yellow-and-black **`R`** emblem slam horizontally shut (often with a zip/whoosh or metallic clang), spin clockwise while loading, and split vertically apart like sliding double doors `[ORIG 00:00:30]`, `[ORIG 00:07:11]`, `[ORIG 00:27:41 – 00:27:47]`, `[ORIG 00:45:38]`, `[ORIG 02:09:50]`.
- **Pre-Battle `VS!` Lightning Splash:** Black screen split diagonally by a jagged yellow-orange striped lightning bolt pitting `ROBIN VS! [OPPONENT]` with comic portraits and guitar power-chords / synth-rock brass stingers `[ORIG 00:05:53]`, `[ORIG 00:12:14]`, `[ORIG 01:56:24]`, `[ORIG 02:48:25]`.
- **Voxel / Pixel-Cube Digitization:** Tapping **`GO!`** on the Battle Case dissolves the 3D figures upward into glowing white 3D cubes; in the arena, white cubes cascade/swirl to materialize both teams during the magenta **`3` – `2` – `1` – `GO!`** countdown (the `O` of battle `GO!` contains the same tiny Robin silhouette as the title screen!), and KO'd figures shatter back into white pixel cubes `[ORIG 00:01:02]`, `[ORIG 00:12:24]`, `[ORIG 00:48:25]`, `[ORIG 00:58:10]`, `[ORIG 01:53:23]`.
- **Diagonal Black/Purple Lightning Split-Screen:** Default neutral combat divides the screen diagonally with a jagged black/dark-purple lightning bolt separating the player (bottom-left) and opponent (top-right); major abilities temporarily break the divider into full-screen cinematic angles before snapping back `[ORIG 00:01:02]`, `[ORIG 00:12:34]`, `[ORIG 01:37:04]`, `[ORIG 02:32:13]`.
- **`THE DAY` Cheering-Sun Splash Screen:** Triggered by paying `200` coins at the Nap Hotel OR automatically whenever the overworld clock rolls over into dawn (even while panning the zoomed-out map!). Features a huge goofy grinning orange cartoon Sun with happy `^ ^` eyes and waving ray-hands beneath blocky red-orange **`THE DAY`** lettering and an upbeat chiptune jingle `[ORIG 00:21:25]`, `[ORIG 00:25:01]`, `[ORIG 00:47:37]`, `[ORIG 01:48:01]`, `[ORIG 02:01:53]`.
- **Reward & Acquisition Fanfares:**
  - **`YOU GOT A THINGY!`** — sunburst item-get fanfare for key story items (Dr. Light's purple top hat, Captain Cold's sparkling `ICE LIGHTBULB`, Hawkgirl's painted Easter Egg, Future Robin's glowing blue crystal, Booster Gold's `I TOTALLY WORK HERE` Crew Badge) `[ORIG 00:36:36]`, `[ORIG 01:04:08]`, `[ORIG 01:59:52]`, `[ORIG 02:11:20]`, `[ORIG 02:37:04]`.
  - **`YOU GOT X LOOSE CHANGE!`** — orange horizontal-striped currency reward card with green continue arrow `[ORIG 00:19:49]`, `[ORIG 00:28:09]`, `[ORIG 02:53:23]`.
  - **Accessory Unlock:** Rotating 3D item bathed in bright green/emerald spotlight rays with effect caption (`Birdarang`, `Green Lantern Battery`, `Superman's Underpants`) `[ORIG 00:36:46]`, `[ORIG 01:48:56]`, `[ORIG 02:03:22]`.
  - **Modchip Unlock:** Spinning microchip over sunburst rays with effect caption (`Curse Chip`, `Insta-Caster`) `[ORIG 00:28:25]`, `[ORIG 02:14:23]`.
  - **Blister-Pack Unboxing & Riddler Mystery Box:** Riddler boxes (black with neon-green `?` and grinning Riddler silhouette band) shake and explode open; shop/prize blister packs spin on sunburst rays with `NEW!` / `RARE+` stamps, flash white, pop their plastic shell apart into stars, and display the 3D figure on a pedestal with **`NEW FIGURE DISCOVERED! X/100`** `[ORIG 00:05:14]`, `[ORIG 00:11:48]`, `[ORIG 00:24:34]`, `[ORIG 02:51:54]`.
  - **Tournament Trophy Reveal:** Wooden/brown `VICTORY!` ribbon drops across the bracket as a bespoke golden trophy (Penguin with umbrella & fish, Boxing Glove, Winged Egg & Maces, Booster Gold bust on coffee cup with fanned smartphones, Slade mask atop crossed judge's gavels & legal scrolls) explodes center-screen in multicolored confetti `[ORIG 01:02:52]`, `[ORIG 01:44:25]`, `[ORIG 01:59:26]`, `[ORIG 02:36:22]`, `[ORIG 02:51:50]`.
- **Letterboxed Cutscenes & Expressive Dialogue:**
  - Major cinematic moments drop black widescreen letterbox bars (opening Hooded Hood showdown, ocean starfish splashdown, John Stewart conjuring the green construct trampoline, Future Robin time-warp arrival) `[ORIG 00:00:33]`, `[ORIG 00:24:48]`, `[ORIG 01:48:40]`, `[ORIG 02:10:31]`.
  - Standard dialogue slides a bright mint-green speed-line bar behind expressive 2D half-body portraits that dynamically swap faces per line (waterfall tears, maniacal grins, deadpan squints, starry `★ ★` eyes, blushing) with color-coded lightning-tail speech bubbles that stack upward as new lines type out `[ORIG 00:04:18]`, `[ORIG 00:31:06]`, `[ORIG 01:16:15]`, `[ORIG 02:52:28]`.

### Anime, Photorealistic & Comic-Book Combat Cut-Ins
- **Anime Eye Staredown (Opening):** Intense diagonal split-screen eye close-up between Robin and The Hooded Hood over flashing cyan-to-red speedlines and electric guitar `[ORIG 00:00:52]`.
- **Radical Robin Moon-Leap Bo-Staff Slam:** Radical Robin vaults past a glowing full moon accompanied by a wolf-howl SFX before diving down to slam his glowing staff `[ORIG 00:06:35 – 00:06:40]`.
- **Radical Cyborg Katana Cut-In:** Dramatic widescreen black-bar anime eye and katana blade flash before Radical Cyborg leaps overhead to slash down `[ORIG 01:32:30]`.
- **Photorealistic Cat-Head Swarm (Silkie Slot 3):** Silkie flashes giant shimmering anime eyes, winks, and summons a swarm of **photorealistic wide-eyed tabby cat heads** that orbit the active figure (and even rain down across the screen, persisting across figure swaps) `[ORIG 01:38:20 – 01:38:26]`, `[ORIG 01:55:06]`.
- **Photorealistic Tortoise Backdrop (Pantha Slot 3):** Pantha leaps before a deadpan giant photorealistic tortoise/shell backdrop to trigger `DEFENSE UP!` `[ORIG 01:49:58]`.
- **Cyborg Binary Bursts:** Tech attacks and battery catches flash cyan **`10100101`** / **`100101`** binary text `[ORIG 01:27:06]`, `[ORIG 02:47:31]`, `[ORIG 02:51:34]`.
- **Heroic Pose Wallpaper:** Casting Robin's or Bumblebee's Power-Up flashes a full-screen yellow/orange scrolling **`SO HEROIC`** comic wallpaper while igniting cyan flames above boosted damage icons `[ORIG 00:49:22]`, `[ORIG 01:34:05]`, `[ORIG 01:58:39]`, `[ORIG 02:49:29]`.
- **Silkie's Junk Regurgitation & Victory Roll:** Eyes bulge neon-green to belch/spit oversized everyday props — striped beach chair, orange traffic cone, purple boulder, red meat/ham chunk, cyan trash can, red boxing glove/boot, silver tin can, and a giant Swiss cheese wedge wearing a red cape — then flips onto its back kicking its little legs on Victory `[ORIG 00:52:48]`, `[ORIG 01:37:17 – 01:39:42]`, `[ORIG 02:08:31]`, `[ORIG 02:47:38]`.
- **Raven's Portal Flair:** Tags out with a happy `^ ^` smile while sinking into a black circular floor portal; Dark Fist summons a black-and-white shadow void with glowing red eyes; Black Portal sucks even solo bosses like Slade completely underground before dropping them back from the sky `[ORIG 00:15:28]`, `[ORIG 00:54:38]`, `[ORIG 01:38:36]`, `[ORIG 02:51:00]`.
- **Batman Beyond Bat-Trap Laser Grid:** Full-screen dark-red laser grid zoom shows a spinning crescent Batarang latching straight onto the opponent's action bar `[ORIG 01:39:28]`.
- **Batmobile Freeze Ray Cinema (Slade's Bat-Signal):** Zooms on the glowing Bat-Signal → blinds screen white with a purple Bat silhouette → icy-finned Batmobile rockets across pink speedlines, skids sideways before all three lined-up Titans, and blasts a multi-hit team-wide Freeze Ray `[ORIG 02:51:14 – 02:51:25]`.
- **Physical On-Field Battle Accessories & Props:** Deployed accessories manifest directly inside the 3D arena while their meter drains (`Birdarang` hovering red-eyed laser drone, glowing green `Kryptonite` crystal, tripod egg-hopper `Waffle Cannon`, barking caped `Krypto`, floating `Golden Trident`, hovering `Mother Box`, `Red Lantern Battery`, spinning golden `Titan Coin`, and `Purple Bat-Signal`) `[ORIG 00:44:44]`, `[ORIG 00:58:00]`, `[ORIG 01:38:28]`, `[ORIG 01:55:08]`, `[ORIG 02:22:56]`, `[ORIG 02:30:06]`, `[ORIG 02:44:10]`, `[ORIG 02:47:30]`, `[ORIG 02:50:48 – 02:50:54]`.
- **Group Moves & Swap Choreography:** Group attacks (Batman Beyond's 3-Batarang throw, Shazam's lightning) and group heals (Starfire's arching rainbow heal) temporarily bring all 3 team figures onto the arena floor simultaneously for individual damage/heal/`DODGE!` popups `[ORIG 01:35:56]`, `[ORIG 01:38:51]`, `[ORIG 02:18:40]`.

### Master Table of Comic Popups & Combat Callouts

| Popup / Text | Visual Style & Context | Citation(s) |
| :--- | :--- | :--- |
| **`LUCKY DUCK!`** | Bold yellow-orange comic popup with bursting 3D yellow rubber ducks & quack SFX on critical hits (1.5× damage; can also show damage embedded, e.g., `LUCKY 18 DUCK!`) | `[ORIG 00:49:36]`, `[ORIG 01:27:02]`, `[ORIG 01:32:36]`, `[ORIG 02:23:08]`, `[ORIG 02:49:49]` |
| **`DODGE!`** | Bold cyan/blue comic text when an attack is completely evaded | `[ORIG 00:35:29]`, `[ORIG 01:15:09]`, `[ORIG 01:32:31]`, `[ORIG 02:04:52]`, `[ORIG 02:51:10]` |
| **`ROOTED!`** | Red popup text + spiked vine cage around target + padlock icons over benched portraits blocking swaps | `[ORIG 00:12:41]` |
| **`TOFU'D!`** | Red/bold callout when a `?` Mystery Tofu resolves (triggers overhead thought-bubble roulette) | `[ORIG 01:28:25]`, `[ORIG 01:34:00]`, `[ORIG 02:27:51]` |
| **`EFFECTS WIPED!`** | Giant exploding cyan water bubble from Cleanse Tofu that puffs away enemy summons/buffs | `[ORIG 01:38:03]`, `[ORIG 01:50:18]` |
| **`SO HEROIC`** | Full-screen scrolling yellow/orange comic wallpaper during Heroic Pose / Power-Up buffs | `[ORIG 00:49:22]`, `[ORIG 01:34:05]`, `[ORIG 01:58:39]`, `[ORIG 02:49:29]` |
| **`BAR SPEED`** (↓ / ↑) | Giant white/purple arrow slamming over a battle bar (cursed bar turns dark purple with skull particles & leftward chevrons) | `[ORIG 00:01:54]`, `[ORIG 01:00:01]`, `[ORIG 01:51:23]`, `[ORIG 02:49:14]` |
| **`DEFENSE UP!`** / **`DEFENSE DOWN!`** | Rising blue shield-and-arrow icons (`DEFENSE UP!`) or floating red-bordered downward shield icons (`DEFENSE DOWN!`, e.g., Kryptonite) | `[ORIG 00:58:00]`, `[ORIG 01:49:58]` |
| **`SHOCKED!`** | Popup on Shazam's purple lightning group attack | `[ORIG 02:18:40]` |
| **`FULL!`** | Green popup when a Heal Tofu triggers on a figure already at max HP | `[ORIG 02:24:11]` |
| **Attack Onomatopoeia** | **`HWAH!`**, **`HI-YA!`** (Radical Robin), **`SPOOKY!`** (Dark Arts), **`BEEP BOOP!`** (Tech / drone hits), **`10100101`** / **`100101`** (Cyborg binary) | `[ORIG 00:06:16]`, `[ORIG 00:06:42]`, `[ORIG 00:35:26]`, `[ORIG 00:35:33]`, `[ORIG 00:58:11]`, `[ORIG 01:27:06]` |
| **Class-Advantage Starbursts** | **`+1 TOTES ADORBS!`** (Cute), **`+8 KARATE!`** (Martial Arts), **`+2 SUPER!`** (Super, with announcer shout), **`+10 TECHNOLOGY!`** (Tech), **`+1`/`+3 OOOOOO!`** or **`□□□□□□!`** *(Dark Arts advantage burst; rendered as six identical hollow box/`O`-glyph fallback rectangles in Chunks 12, 13, 14, and 16)* | `[ORIG 00:49:36]`, `[ORIG 01:51:28]`, `[ORIG 01:52:08]`, `[ORIG 02:04:47]`, `[ORIG 02:23:08]`, `[ORIG 02:30:16]`, `[ORIG 02:32:14]`, `[ORIG 02:50:20]` |
| **Shop & UI Warnings** | **`NOT ENOUGH LOOSE CHANGE!`** (red popup on unaffordable item), **`THAT'S ONE FULL CART!`** (white banner + buzz on 6th cart figure), **`YOUR SQUAD IS FULL! TRY UNEQUIPPING ONE OF YOUR FIGURES!`** | `[ORIG 00:22:08]`, `[ORIG 00:23:10]`, `[ORIG 00:47:11]`, `[ORIG 02:12:52]` |

---

## 5. Audio, Voice Acting & Comedy/Tone Patterns

### Notable Voice Acting (VO) Moments
Standard story dialogue uses rapid chiptune **typewriter text blips**, punctuated by voiced reaction clips, battle barks, and full VO on key cutscenes and shop gags:
- **Robin:**
  - Title screen meta-VO questioning how they got a sequel `[ORIG 00:00:22]`.
  - Opening lair challenge & victory celebration; `CHOOSE YOUR TITAN` boast claiming he is the obvious choice `[ORIG 00:00:35]`, `[ORIG 00:04:08]`.
  - Overworld idle obsession line: *"More figs... must have more! Wh-wh-what? N-no, I don't have a problem, YOU have a problem!"* `[ORIG 00:25:18 – 00:25:23]`.
  - Toy shop peg-flicking & cart gags: *"Do not want! Lame!"*, *"Shut up and take my money!"*, *"Yoink!"*, and Tower inspection praise (*"worth a million billion coins!"* style line) `[ORIG 00:25:38]`, `[ORIG 01:22:10]`, `[ORIG 02:12:50]`, `[ORIG 02:13:29]`.
  - Cutscene / battle barks: *"You!"*, *"Haha, why yes!"*, *"Um... right."*, *"Um... hello?"*, *"Um, no."*, *"Haha!"*, *"End of the line."*, *"Go! Go! Go!"*, *"Let me at 'em!"*, *"Why, thank you!"* `[ORIG 00:58:52]`, `[ORIG 01:56:08]`, `[ORIG 02:15:22]`, `[ORIG 02:31:15]`, `[ORIG 02:49:26]`, `[ORIG 02:49:40]`.
- **Pre-Battle `"BOOM!"` Taunt Line:** *"I hope you brought your homework, 'cause you're about to get schooled! BOOM!"* — observed during pre-battle Team Select in both Chunk 16 (`[ORIG 02:31:30]`, logged as Booster Gold's boast on the Final Team Select screen) and Chunk 18 (`[ORIG 02:48:28]`, logged as Robin's voiced quip on Slade's Final Team Select screen). *(Both raw logs captured the exact same verbatim line at the start of a tournament final Team Select screen.)*
- **Raven:**
  - Dry, deadpan battle lines: *"All right, I'm here."*, *"My turn."*, *"Can I go now?"*, *"Azarath Metrion Zinthos!"* `[ORIG 00:15:25 – 00:15:32]`, `[ORIG 00:59:59]`, `[ORIG 01:15:18]`, `[ORIG 02:49:12]`, `[ORIG 02:50:59]`.
  - **Deadpan Battle Countdown (Battle #27):** Raven voices the match countdown herself: *"Three... Two... One... uh, go."* `[ORIG 02:32:01]`.
- **Cyborg:** Energetic battle/victory barks: *"Booyah!"*, *"Look at my win-win dance!"*, *"Yeah, that's what I'm talking about!"*, *"This is what a champion looks like!"*, plus a playful high-pitched *"Adorable!"* `[ORIG 00:58:14]`, `[ORIG 00:58:34]`, `[ORIG 02:47:35]`, `[ORIG 02:51:33 – 02:51:40]`.
- **Villains & Guest Characters:**
  - **The Hooded Hood:** Deep theatrical villain welcome and maniacal laugh `[ORIG 00:00:46]`.
  - **The Penguin & Benedict:** Irritated squawking/quacking audio clips (*"Quack, quack, quack, quack!"*, *"Mwak wak wak!"*, *"Waaark!"*) `[ORIG 00:48:32]`, `[ORIG 00:58:55 – 00:59:05]`, `[ORIG 01:03:39]`.
  - **Slade:** Unvoiced typewriter text in dialogue, but delivers an audible maniacal laugh (`"Ha ha ha ha ha!"`) mid-battle after dropping back out of Raven's Dark Portal `[ORIG 02:51:03]`.
  - **See-More:** Exclaims *"Ouch!"* on poison ticks `[ORIG 00:15:23]`.
  - **Batcow & Owl Villain:** Stern/sad cow moos (`"Moooo."` / `"moooooooo"`) for Batcow `[ORIG 01:11:05]`, `[ORIG 01:15:58]`; cartoon owl hoot cue for Talon Agent's *"That was a hoot!"* `[ORIG 00:45:45]`.
  - **Announcers:** Energetic countdown variations (*"Three! Two! One! Go, go, go!"*, *"3... 2... 1... GO, YO!"*), figure unboxing name callout (*"Jessica Cruz!"*), `"Breaking news!"` ticker intro, and `"SUPER!"` class-advantage shout `[ORIG 00:12:30]`, `[ORIG 00:24:40]`, `[ORIG 02:10:00]`, `[ORIG 02:32:14]`, `[ORIG 02:49:02]`.

### Sound Cues, Ambient Weather & Music Shifts
- **City & Mode Music Shifts:** Upbeat synth-rock on Title Screen; smooth jazzy Muzak inside Titans Tower elevator; moody noir bassy ambiance under constant slanted rain in Gotham City; jazzy lounge brass fanfare for the Iceberg Lounge tournament; punchy guitar power-chords / synth-rock brass on `VS!` screens; rhythmic chiptune/hip-hop loop on Team Select; upbeat pop/action music in battles `[ORIG 00:00:22]`, `[ORIG 00:03:52]`, `[ORIG 00:27:46]`, `[ORIG 00:48:35]`, `[ORIG 01:56:24]`.
- **Distinctive SFX Polish:**
  - Crisp ascending metallic coin chimes on overworld pickups; arcade slot-machine beeps + ascending tick chimes on Tofu heals; celebratory chimes on level-ups, awards, and item fanfares `[ORIG 00:10:45]`, `[ORIG 01:10:57]`, `[ORIG 01:55:53 – 01:56:00]`.
  - Comedic one-off SFX: dramatic orchestral/brass sting on *"THE JUSTICE LEAGUE!"* `[ORIG 00:09:05]`; wolf howl during Radical Robin's moon-leap slam `[ORIG 00:06:36]`; mechanical toilet flush + elevator clunk into the Batcave `[ORIG 01:10:17]`; shopping-cart metal wheel squeaks while scrolling pegboards `[ORIG 02:12:18]`; loud burp SFX on Silkie's bubble attack `[ORIG 02:08:27]`; rising charge-up whine on Starfire's Laser Eyes `[ORIG 02:32:13]`; heavy metallic slam/clang on Robin `R` doors and red `X` bracket stamps `[ORIG 01:55:51]`, `[ORIG 02:09:50]`.

### Comedy, Deadpan Contrast & Fourth-Wall Tone Patterns
- **Opening Hard-Cut Anti-Climax:** Intense anime guitar staredown between Robin and The Hooded Hood hard-cuts to dead silence broken only by frantic rapid thumb-tapping as both stand casually side-by-side hunched over pink handheld pads `[ORIG 00:00:52 – 00:01:01]`.
- **Immediate Contradiction & Meta Humor:**
  - Robin swears he will never forget Teeny Titans → `A YEAR OR TWO LATER...` opens with Robin completely forgetting what Teeny Titans were, while Beast Boy sobs (`WAAAAAAA`) over selling all his figs for two red fidget spinners `[ORIG 00:02:28 – 00:03:18]`.
  - Confirmation modal warns *"THIS CHOICE CANNOT BE UNDONE LATER. (NO PRESSURE!)"* `[ORIG 00:04:08]`.
  - Wonder Woman calmly reminds a panicked Robin *"they're just toys"*, prompting an angry scowl `[ORIG 02:09:30]`.
  - Superman jokes that **Wonder Woman** figures are impossible to find because she's so popular right now `[ORIG 02:37:55]`.
  - The Movie Lot Gate Guard breaks the fourth wall while openly soliciting a 10-figure bribe: *"Don't you wish everything in life was this direct?"* / offering to *"cut to the chase at this point"* `[ORIG 02:11:55]`, `[ORIG 02:14:15]`.
  - Booster Gold charges `5,000` coins for an autograph (*"That's three zeroes"*) + `500` for a headshot, pitches his tournament as *"totally guild-rules-compliant"* for *"great brand exposure"*, and shouts *"It's Booster Time! Trademark pending."* `[ORIG 02:15:35 – 02:15:55]`, `[ORIG 02:31:20]`.
- **Deadpan Subversions & Running Character Gags:**
  - **Commissioner Gordon:** Obliviously misnames Robin (*"original Robin or the girl one?"*, *"Louie D.?"*, *"Tony Tickles?"*), relentlessly offers Robin **snickerdoodles**, and sends Robin to Wayne Manor because *"Batman is always hanging out over there"* without connecting Bruce Wayne to Batman `[ORIG 00:29:28 – 00:30:10]`, `[ORIG 01:04:35]`, `[ORIG 01:06:15 – 01:06:32]`.
  - **Dr. Light:** Dryly dismantles superhero-name literalism: *"you don't carry around a bunch of BIRDS around, do you, Robin?"* `[ORIG 00:31:22]`.
  - **Rainbow Raider:** Robin stares skeptically that someone in a rainbow suit was ever a supervillain; Roy G. Bivolo proudly owns his pun name and cries **`LOOK AT DEM COLORS!`** `[ORIG 00:38:25]`, `[ORIG 00:39:40]`.
  - **Hawkgirl & Creepy Easter Bunny:** Hawkgirl is briefly offended when Robin asks for *"one of your eggs"*; the Creepy Easter Bunny then stares with giant sparkling blue anime eyes insisting on watching Robin eat all 6 painted eggs whole (*"Mmmmmmmmyes!"*) before letting him tunnel into the Hall of Justice `[ORIG 01:59:35]`, `[ORIG 02:02:15 – 02:02:50]`.
  - **Gayle from HR:** Refers to Superman as **"Mr. El"** and hands out **Superman's Underpants** as official Hall of Justice "Justice Swag" `[ORIG 02:03:05 – 02:03:25]`.
  - **Slade's Grand Villain Twist:** Built an entire front firm (**`The Law Offices of Samuel, Louise, Anthony, Dennis & Edward`** = **S.L.A.D.E.**), mind-controlled the Justice League (causing Batman's week-long migraine), and endured **8 years of law school** solely because a kid in the park made a Batman figure **toot in a Slade figure's face** (`"A TOOT!!"`); Robin then pedantically critiques the title *"Slade's Unexpected and Climactic Final Tournament of Doom"* as not "unexpected" if announced `[ORIG 02:39:00 – 02:41:05]`.
  - **Ending Anti-Climax:** Slade escapes in a rocket jet-chair promising to return *"next time (very soon)"*; the other Titans arrive right after the fight ends, Cyborg admits he only asked about Slade to be polite while Raven says she's bored, everyone ignores Robin fishing for credit, and the team immediately pivots from saving the company to chasing a 50%-off toy sale `[ORIG 02:52:15 – 02:53:22]`.
- **In-Game Text Quirks & Intentional/Unintentional Spelling Details Observed:**
  - *Intentional jokes:* `I, M, R, I, C, H.` (Wayne Manor keypad code) `[ORIG 01:06:28]`, `I TOTALLY WORK HERE` (Crew Badge) `[ORIG 02:37:04]`, `"get strated"` (Prince Scamiand'r scam email) `[ORIG 01:06:55]`, `BOO$TER GOLD$` (using `$` for `S` on the backlot sign) `[ORIG 02:16:24]`, `SUPERMAN INSIDE DON'T COME IN` / `SUPERMAN MOVIE DON'T COME IN` (hand-painted red warnings on the closed set doors) `[ORIG 02:14:58]`, `[ORIG 02:37:33]`.
  - *Minor text typos/discrepancies observed:* `ICEBURG LOUNGE` in mission text vs. `ICEBERG LOUNGE` on the neon building sign `[ORIG 00:36:52]`, `[ORIG 00:48:28]`; `"carry around a bunch of BIRDS around"` `[ORIG 00:31:22]`; `"suspciciously significant..."` `[ORIG 01:17:14]`; `CATWOMA / N` text wrap on Catwoman's card back `[ORIG 00:46:45]`; `UNDER NEW MANAGER` vs. `UNDER NEW MANAGEMENT` on the Shady District / Law Office neighbor banner `[ORIG 00:11:45]`, `[ORIG 02:38:58]`, `[ORIG 02:53:26]`; `"Rainbow Coins"` in Rainbow Raider's inbox flyer vs. `"Repaint Tokens"` in shop UI `[ORIG 00:37:34]`, `[ORIG 00:38:36]`.

---

## 6. "Little Things" Checklist (Interactive World Touches)

A compact master checklist of small interactive touches, environmental life, and background gags observed across cities and interiors:

### Interactive Coin, Loot & Easter-Egg Props
- [x] **Tappable Pink Smiley-Face Balloons:** Floating in streets, parks, and beaches; popping triggers a ~3-second delayed coin fountain awarding **`+50` coins** `[ORIG 00:24:24 – 00:24:27]`, `[ORIG 00:25:06 – 00:25:15]`, `[ORIG 02:11:40]`, `[ORIG 02:38:52]`.
- [x] **Dumpsters & Tipped Trash Cans:** Tapping/approaching specific dumpsters and overturned metal trash cans either bursts out **`+50` coins** `[ORIG 00:38:10]`, `[ORIG 01:46:48]`, uncovers a hidden **Riddler Mystery Box** tucked behind dumpsters (`Swamp Thing` `[ORIG 00:11:48]`), or scrolls the empty-trash ticker **`NOPE, NOTHIN' GOING [ON...]`** `[ORIG 00:12:00]`.
- [x] **Thomas & Martha Wayne Portrait:** Tapping the giant gold-framed portrait on Wayne Manor's grand staircase landing sprays **`+50` coins** `[ORIG 01:10:07]`.
- [x] **Wayne Manor Gym Potted Plant:** Tapping the potted plant in the lower-right corner of the boxing gym bursts **`+50` coins** (and respawns across sessions/visits!) `[ORIG 01:23:32]`, `[ORIG 01:23:48]`.
- [x] **Hidden Behind-Building Pickups:** Collectibles like the **`Curse Chip`** hide completely behind building roofs, revealing an orange downward arrow when Robin walks behind the wall `[ORIG 00:28:24]`.
- [x] **Pier-End Riddler Mystery Box:** Walking to the tip of Jump City's wooden beach pier springs a neon-green `?` Riddler Mystery Box (`Jessica Cruz`) `[ORIG 00:24:32]`.
- [x] **Batcomputer Riddler Mystery Box:** Approaching the Batcave Batcomputer pops a Riddler Mystery Box (`Billy Numerous`) `[ORIG 01:10:27]`.
- [x] **Loose Street & Corridor Coins:** Individual spinning gold coins scattered along roads, bridges, and Wayne Manor hallways grant **`+5` coins** each (or `+10` on certain street pickups) with ascending metallic chimes `[ORIG 00:10:45]`, `[ORIG 00:27:26]`, `[ORIG 01:08:25]`, `[ORIG 01:10:57]`, `[ORIG 01:23:10]`.
- [x] **Mid-Battle Tappable Coins & `?` Tofus:** Gold coins (`+5` each) and `?` Mystery Tofu cubes physically bounce onto the arena floor during combat for live tapping `[ORIG 00:01:38]`, `[ORIG 00:06:22]`, `[ORIG 01:37:17]`, `[ORIG 02:44:15]`.
- [x] **Long-Range Tap-to-Collect Quest Objects:** Hidden Metropolis Easter Eggs (behind park bushes, between skyscrapers, and perched high atop a purple arch bridge) can be tapped from the street `[ORIG 01:47:56]`, `[ORIG 02:00:43]`, `[ORIG 02:01:08]`, `[ORIG 02:01:42]`.

### World Traversal, Shortcuts & Interactive Flavor Objects
- [x] **Bathroom Toilet Flush Warp:** Tapping Wayne Manor's sparkling upstairs toilet pops the lid; tapping again flushes Robin straight down into the **Batcave** with a mechanical flush/elevator clunk `[ORIG 01:10:13 – 01:10:19]`.
- [x] **Batpole Ascent & Unattended Batmobile:** Riding the Batcave's purple Batpole zips Robin straight up into Batman's bedroom; inspecting the parked Batmobile triggers Robin's tempted *"So tem[pting]..."* monologue `[ORIG 01:10:42]`, `[ORIG 01:16:11]`.
- [x] **Manhole Fast Travel:** Street manholes pop open on approach and let players warp across city districts via the map `[ORIG 00:19:42]`, `[ORIG 01:08:33]`, `[ORIG 02:01:46 – 02:01:56]`.
- [x] **Wayne Manor Gate Keypad & Easter Bunny Burrow:** Robin physically punches **`I, M, R, I, C, H.`** into the manor gate keypad `[ORIG 01:08:42]`; Robin literally tunnels beneath the Hall of Justice and pops out of a **carrot-ringed dirt burrow** inside the reception lobby `[ORIG 02:02:51]`.
- [x] **Permanent World State Changes:** John Stewart's emerald **construct trampoline** stays permanently manifested at Hawkgirl's tree `[ORIG 01:48:40]`, the Movie Lot security barrier raises permanently open `[ORIG 02:14:18]`, and Slade's Law Office remains permanently transformed into his open-jawed spiked mech-tower in the overworld `[ORIG 02:39:15]`, `[ORIG 02:41:11]`, `[ORIG 02:52:09]`.
- [x] **Wayne Manor Secret Broom Closet:** Downstairs left door opens into a tiny closet hiding a rainbow-suited painter NPC beside an `"R"` easel and shelves of Batman-emblem paint cans `[ORIG 01:09:53]`.

### Dynamic Time-of-Day, Weather & Idle Character Life
- [x] **Day/Night Shop Closures & NPC Schedules:** Shops like **`KRYPTO'S`** close at night with a **`CLOSED UNTIL [sun icon]`** door sign and red entry pad; Metropolis Park dynamically swaps nighttime and daytime NPC populations at sunrise `[ORIG 01:47:52 – 01:48:03]`.
- [x] **Nap Hotel & Sparkling Park Benches:** Players can pay `200` coins at the `Zzz` Nap Hotel to force **`THE DAY`** `[ORIG 00:21:21]`, or use sparkling benches (`Zzz` map icon) to advance time—required because Gordon refuses to light the Bat-Signal in daylight `[ORIG 01:05:10 – 01:05:35]`, `[ORIG 02:00:48]`.
- [x] **Persistent City Weather:** Gotham City stays gloomy and continuously raining even immediately after **`THE DAY`** sun splash screen `[ORIG 00:47:37]`.
- [x] **Protagonist Idle Animations:** Standing idle in the street makes Robin pull out and admire a tiny red-and-blue mini Robin action figure `[ORIG 00:09:44]`; lingering in Booster Gold's menu makes overworld Robin cross his arms and look around impatiently `[ORIG 02:16:04 – 02:16:23]`.
- [x] **Overworld vs. Battle Repaint Separation:** Custom figure repaints update 3D models and projectiles in Team Select and Battle (even turning Robin's Birdarang red!) while overworld Robin and 2D dialogue portraits keep his classic red/green/yellow suit `[ORIG 00:41:21]`, `[ORIG 01:56:08]`, `[ORIG 02:15:10]`.

### Background Easter Eggs & Environmental Storytelling
- [x] **Teeny-Pad-Playing Snail:** During the `A YEAR OR TWO LATER...` Titans Tower shot, an orange snail with a purple shell sits on a pink rock tapping a miniature pink Teeny Pad `[ORIG 00:02:39]`.
- [x] **Ocean Starfish Drop-In:** A letterboxed cinematic pan on Jump City Beach shows a cute pink/purple starfish dropping from the sky with a splash and bobbing in the bay `[ORIG 00:24:48 – 00:24:55]`.
- [x] **Tiny Robin Posters:** Miniature Robin posters are secretly pasted onto background objects (Jump City beach tiki hut pole, under the pier, and alley dumpster beside the Nap Hotel) `[ORIG 00:24:22]`, `[ORIG 00:24:58]`.
- [x] **Alfred's Continuity-Breaking Bubble Bath:** While Alfred stands formally downstairs in Wayne Manor's foyer, entering the upstairs bathroom reveals Alfred simultaneously soaking in a pink clawfoot bubble bath wearing a pink shower cap, his black bowtie, and holding a pink loofah `[ORIG 01:10:10]`.
- [x] **Justice League Coffee Mugs:** Three themed mugs (Flash lightning bolt, Green Lantern emblem, Batman logo) sit left out on the Hall of Justice conference table `[ORIG 02:03:55]`.
- [x] **Gordon's `I ♥ [Bat]` Mug & Flexing Billboard:** Commissioner Gordon flexes on the GCPD roof holding an `I ♥ [Bat-symbol]` coffee mug, matching the rooftop **`JOIN GCPD TODAY!`** billboard showing a hyper-muscular Gordon `[ORIG 00:28:49 – 00:28:54]`.
- [x] **Bruce Wayne & Batman Narcissism Decor:** `W TOYS` walls display framed **`Wayne — CEO OF THE MONTH — ALWAYS`** plaques `[ORIG 00:46:05]`; Wayne Manor's gym and hallway feature framed portraits of Batman flexing in tiny orange briefs and a grinning Bruce Wayne `[ORIG 01:23:23]`, `[ORIG 01:24:00]`; Batman sleeps in full cowl, bat-pajamas, and a Batman-headboard bed with a yellow Bat-rug `[ORIG 01:16:15]`.
- [x] **Background World Cameos & Signage:** **Solomon Grundy** in Gotham's cemetery and **`ACE CHEMICAL`** on the title flyover `[ORIG 00:48:18 – 00:48:26]`; **John Stewart** nervously holding a pink flower bouquet outside Hawkgirl's tree `[ORIG 02:00:24]`; **`LOD`** (Legion of Doom) alley poster behind the Hall of Justice `[ORIG 01:46:45]`, `[ORIG 02:02:05]`; torn Superman poster sticking out of a Shady District dumpster `[ORIG 00:16:12]`; graffiti reading `HARD`, `SCARECROW`, and `HA HA HA` `[ORIG 00:11:45]`, `[ORIG 00:40:00]`; rooftop ads (`MOVIE LOT TOURS`, `B'WANA NEW FIGS!`, Penguin's `THESE DEALS ARE A STEAL!`, `VOICES` and `ALFRED` movie posters on the studio lot wall) `[ORIG 00:04:26]`, `[ORIG 00:07:59]`, `[ORIG 00:48:06]`, `[ORIG 02:11:40]`; ambient street dogs in Jump City `[ORIG 00:08:03]`, `[ORIG 00:20:09]`; cheese doodle pinned in the `FALAFEL!` truck window `[ORIG 01:08:10]`; and Gayle's Batman-stickered HR clipboard `[ORIG 02:02:56]`.
