# AGENTS.md — DevilutionX AI Agent Guide

## Project Overview

DevilutionX is a source port of Blizzard's Diablo I (1996) and its Hellfire expansion, reverse-engineered from the original binary. It is written in C++20, uses CMake, and targets 13+ platforms including Linux, Windows, macOS, Android, iOS, Nintendo Switch, PS Vita, PS4, Xbox, 3DS, Amiga, and more. The project replaces proprietary dependencies with open-source equivalents while preserving gameplay fidelity.

**Namespace:** All game code lives in `namespace devilution`.

**Graphics backend:** SDL (supports SDL 1.2, SDL 2, and SDL 3 via compile flags).

---

## Build System

**CMake 3.22+** with **vcpkg** for dependency management.

```bash
# Typical Linux build
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j$(nproc)

# Run tests
cmake --build build --target test

# Key CMake options
-DUSE_SDL1=ON          # Use SDL 1.2 instead of SDL 2
-DUSE_SDL3=ON          # Use SDL 3
-DNONET=ON             # Disable networking
-DNOSOUND=ON           # Disable audio
-DPACKET_ENCRYPTION=ON # Enable libsodium encryption
-DBUILD_TESTING=ON     # Build test suite
```

**Dependencies** (via vcpkg.json): fmt, bzip2, lua, magic-enum, SDL2/SDL3, SDL_image, SDL3_mixer, SDL_audiolib, libzt (ZeroTier), libsodium, asio, googletest, benchmark.

---

## Source Code Architecture

### Directory Layout

```
Source/
├── diablo.h/cpp          # Main entry, game loop, global state
├── player.h/cpp          # Player struct, stats, inventory, equipment
├── monster.h/cpp         # Monster AI, modes, spawning
├── items.h/cpp           # Item system (normal/magic/unique), affixes
├── missiles.h/cpp        # Projectiles and spell effects
├── objects.h/cpp         # Interactive world objects (chests, shrines, etc.)
├── msg.h/cpp             # Network message protocol (~100 command types)
├── multi.h/cpp           # Multiplayer synchronization
├── spells.h/cpp          # Spell casting logic
│
├── engine/               # Core engine
│   ├── render/           # Rendering pipeline (dun_render, clx_render, scrollrt, text_render, light_render)
│   ├── clx_sprite.hpp    # CLX sprite format (Diablo's native bitmap format)
│   ├── palette.cpp       # 256-color palette management
│   ├── sound.cpp         # Audio playback
│   ├── random.hpp        # Deterministic RNG (critical for multiplayer sync)
│   ├── path.h            # A* pathfinding
│   ├── point.hpp         # 2D Point type
│   ├── displacement.hpp  # Relative offset type
│   └── animationinfo.h   # Animation frame data
│
├── levels/               # Dungeon generation
│   ├── drlg_l1-l4.cpp   # Procedural generation for 4 dungeon tilesets
│   ├── gendung.cpp       # General dungeon utilities
│   ├── town.cpp          # Town level
│   ├── themes.cpp        # Thematic room generation
│   └── trigs.cpp         # Level trigger system
│
├── controls/             # Input handling
│   ├── plrctrls.cpp      # Player control processing (largest file ~80KB)
│   ├── controller.cpp    # Gamepad abstraction
│   ├── devices/          # Keyboard/joystick backends
│   └── touch/            # Touch input
│
├── panels/               # In-game UI panels
│   ├── charpanel.cpp     # Character sheet
│   ├── mainpanel.cpp     # Main HUD
│   ├── spell_book.cpp    # Spell book UI
│   └── console.cpp       # Developer console
│
├── DiabloUI/             # Menu system (main menu, hero select, multiplayer lobby)
│
├── dvlnet/               # Networking layer
│   ├── abstract_net.h    # Network interface abstraction
│   ├── tcp_client.cpp    # TCP client (port 6112)
│   ├── tcp_server.cpp    # TCP server
│   ├── protocol_zt.cpp   # ZeroTier P2P protocol
│   └── loopback.cpp      # Single-player networking shim
│
├── lua/                  # Lua scripting engine (Sol2 bindings)
│   ├── lua_event.cpp/hpp # Event dispatch system
│   ├── lua_global.cpp    # Global Lua state
│   ├── repl.cpp          # In-game Lua REPL
│   └── modules/          # Lua API modules (see Modding section)
│
├── tables/               # Static game data tables
│   ├── playerdat.hpp     # Player class definitions
│   ├── itemdat.h         # Item database
│   ├── monstdat.h        # Monster database
│   ├── spelldat.h        # Spell data
│   ├── misdat.h          # Missile data
│   └── objdat.h          # Object data
│
├── data/                 # TSV data file parser
│   ├── parser.hpp        # Generic TSV parser
│   ├── record_reader.cpp # Record-based reading
│   └── value_reader.cpp  # Typed value extraction
│
├── qol/                  # Quality-of-life features
│   ├── stash.cpp         # Shared item stash
│   ├── monhealthbar.cpp  # Monster health bars
│   ├── itemlabels.cpp    # Ground item labels
│   ├── floatingnumbers.cpp # Damage numbers
│   ├── xpbar.cpp         # Experience bar
│   └── autopickup.cpp    # Auto-pickup gold
│
├── mpq/                  # MPQ archive file system
├── platform/             # Platform-specific code (android, ios, switch, vita, ctr)
├── storm/                # STORM library compatibility layer
├── utils/                # Utilities (file I/O, display, logging, INI config, hashing)
└── discord/              # Discord Rich Presence integration
```

### Game Loop

The main game loop in `diablo.cpp` processes entities in a fixed order each tick:

```
GameLogicStep::ProcessPlayers    → Player actions, movement, combat
GameLogicStep::ProcessMonsters   → Monster AI, pathfinding, attacks
GameLogicStep::ProcessObjects    → Object interactions (doors, chests, shrines)
GameLogicStep::ProcessMissiles   → Projectile movement, collision, effects
GameLogicStep::ProcessItems      → Item drop/pickup processing
GameLogicStep::ProcessTowners    → Town NPC behavior
```

**Critical invariant:** The RNG in `engine/random.hpp` is deterministic and shared across all clients in multiplayer. Modifying RNG call order or count will desync multiplayer games.

### Key Constants

- `NUMLEVELS = 25` — Total dungeon levels
- Max players: 4
- Max monsters: 200
- Max items: 127
- Inventory: 40 cells (10x4 grid)
- Equipment slots: 7
- Game IDs: `DRTL` (Diablo), `HRTL` (Hellfire), `DSHR`/`HSHR` (Spawn editions)

### Networking

- Lockstep multiplayer — all clients run the same game logic with the same RNG seed
- Messages defined in `msg.h` with ~100 command types
- Default TCP port: 6112
- ZeroTier for NAT-traversed internet play
- Optional libsodium packet encryption

---

## Modding System (v1.6.0+)

### Three Modding Tiers

#### 1. Textdata Mods (No Programming)

Edit TSV files in `assets/txtdata/` to change game data:

```
assets/txtdata/
├── Experience.tsv                    # XP table
├── classes/
│   ├── classdat.tsv                  # Class definitions
│   └── {warrior,rogue,sorcerer,monk,bard,barbarian}/
│       ├── attributes.tsv            # Base stats, level-up bonuses
│       ├── animations.tsv            # Animation data
│       ├── sounds.tsv                # Sound mappings
│       ├── sprites.tsv               # Sprite sheets
│       └── starting_loadout.tsv      # Starting items
├── items/
│   ├── itemdat.tsv                   # All items
│   ├── item_prefixes.tsv             # Magic prefixes
│   ├── item_suffixes.tsv             # Magic suffixes
│   └── unique_itemdat.tsv            # Unique items
├── monsters/
│   ├── monstdat.tsv                  # Monster stats and behavior
│   └── unique_monstdat.tsv           # Unique/boss monsters
├── missiles/
│   ├── misdat.tsv                    # Missile definitions
│   └── missile_sprites.tsv           # Missile graphics
├── objects/objdat.tsv                # World objects
├── quests/questdat.tsv               # Quest definitions
├── spells/spelldat.tsv               # Spell data
├── towners/
│   ├── towners.tsv                   # Town NPC data
│   └── quest_dialog.tsv              # NPC quest dialog
├── text/textdat.tsv                  # Game text strings
└── sound/effects.tsv                 # Sound effect mappings
```

**Mod installation:** Place modified TSVs in `<PrefPath>/mods/<mod_name>/txtdata/...`

**PrefPath locations:**
- Windows: `%APPDATA%\diasurgical\devilutionx\`
- Linux: `~/.local/share/diasurgical/devilutionx/`
- macOS: `~/Library/Application Support/diasurgical/devilutionx/`

#### 2. Lua Mods (Event-Driven Scripting)

Lua mods use an event-driven architecture with Sol2 C++ bindings.

**Mod structure:**
```
<PrefPath>/mods/<mod_name>/
└── lua/mods/<mod_name>/init.lua
```

**Available Lua events** (from `Source/lua/lua_event.hpp`):
- `MonsterDataLoaded` — After monster table is loaded
- `UniqueMonsterDataLoaded` — After unique monster table is loaded
- `ItemDataLoaded` — After item table is loaded
- `UniqueItemDataLoaded` — After unique item table is loaded
- `StoreOpened(townerName)` — When a shop/NPC store opens
- `OnMonsterTakeDamage(monster, damage, damageType)` — Monster takes damage
- `OnPlayerGainExperience(player, exp)` — Player gains XP
- `OnPlayerTakeDamage(player, damage, damageType)` — Player takes damage
- `LoadModsComplete` — All mods finished loading
- `GameDrawComplete` — Frame rendering complete
- `GameStart` — Game session begins

**Lua API modules** (in `Source/lua/modules/`):
- `audio` — Sound playback control
- `dev` — Debug/development tools (player stats, gold, items, monsters, level warps, quests, search, display)
- `floatingnumbers` — Floating damage number display
- `hellfire` — Hellfire expansion specifics
- `i18n` — Translation/internationalization
- `items` — Item creation and modification
- `log` — Logging
- `monsters` — Monster spawning and behavior
- `player` — Player data access
- `render` — Custom rendering hooks
- `system` — System-level functions
- `towners` — Town NPC scripting and dynamic dialog

**Example Lua mod** (restore mana on visiting Adria):
```lua
local events = require("devilutionx.events")
local audio = require("devilutionx.audio")
local player = require("devilutionx.player")

events.StoreOpened.add(function(townerName)
    if townerName == "adria" then
        local p = player.get()
        if p._pMana < p._pMaxMana then
            p._pMana = p._pMaxMana
            audio.playEffect("spell/mana.wav")
        end
    end
end)
```

**Adding new Lua events:** Add a declaration in `lua_event.hpp`, implement the `CallLuaEvent` dispatch in `lua_event.cpp`, and call it from the appropriate game logic location.

**Adding new Lua modules:** Create a `.cpp` file in `Source/lua/modules/`, register bindings via Sol2, and add the file to `Source/CMakeLists.txt`.

#### 3. Binary Mods (Source Modification)

For full control, modify the C++ source and recompile. Minimum changes to avoid conflicts:
- `CMakeLists.txt` — Project name
- `Source/diablo.h` — Game ID (for multiplayer distinction)
- `Source/discord/discord.cpp` — Discord game ID
- `Source/pfile.cpp` — Save file names and passwords
- `Source/utils/paths.cpp` — Save folder names

---

## Testing

**Framework:** Google Test + Google Benchmark

```bash
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
cd build && ctest
```

**Test files** are in `test/` (70+ files). Key test categories:
- Unit: `random_test.cpp`, `items_test.cpp`, `missiles_test.cpp`, `player_test.cpp`, `path_test.cpp`
- Integration: `pack_test.cpp` (save/load), `data_file_test.cpp` (TSV parsing)
- UI: `inventory_ui_test.cpp`, `spell_ui_test.cpp`, `visual_store_test.cpp`
- Benchmarks: `clx_render_benchmark.cpp`, `dun_render_benchmark.cpp`, `light_render_benchmark.cpp`, `path_benchmark.cpp`

---

## Code Conventions

- **Namespace:** `devilution` (nested: `devilution::lua`, `devilution::net`)
- **Includes:** Use `#pragma once` for header guards
- **Formatting:** Enforced by `.clang-format` and `.clang-tidy` (run `clang-format` before committing)
- **Types:** Use fixed-width integers (`int32_t`, `uint8_t`, etc.) for game data; `Point` for coordinates, `Displacement` for offsets
- **Globals:** Many global variables exist (legacy from reverse engineering). Key ones:
  - `gbIsHellfire` — Running Hellfire expansion
  - `gbIsSpawn` — Running shareware/spawn edition
  - `MyPlayer` / `Players[]` — Player data
  - `Monsters[]` — Active monsters
  - `Items[]` — Active items
  - `currlevel` — Current dungeon level
- **Enums:** Use `enum class` for new code; many legacy `enum` types exist
- **SDL compatibility:** Wrap SDL version differences with `#ifdef USE_SDL1` / `#ifdef USE_SDL3`; shared code uses SDL2 API names with backport headers in `utils/sdl2_backports.h` and `utils/sdl2_to_1_2_backports.h`
- **Test macro:** `DVL_API_FOR_TEST` exposes symbols for testing

---

## Platform Abstraction

Platform-specific code is isolated in:
- `Source/platform/` — Per-platform initialization (android, ios, switch, vita, ctr)
- `Packaging/` — 20 platform-specific packaging configs
- `CMake/` — Toolchain files for cross-compilation
- `.github/workflows/` — CI for all platforms

When adding features, prefer SDL abstractions. Only add platform-specific code in `Source/platform/` if the SDL API doesn't cover the need.

---

## Common Modding Patterns

### Adding a New Item
1. Add entry to `assets/txtdata/items/itemdat.tsv`
2. If unique: add to `assets/txtdata/items/unique_itemdat.tsv`
3. If new affixes: add to `item_prefixes.tsv` / `item_suffixes.tsv`
4. For binary mods: update `Source/tables/itemdat.h` and related enums

### Adding a New Monster
1. Add entry to `assets/txtdata/monsters/monstdat.tsv`
2. If unique/boss: add to `assets/txtdata/monsters/unique_monstdat.tsv`
3. For binary mods: update `Source/tables/monstdat.h`

### Adding a New Spell
1. Add entry to `assets/txtdata/spells/spelldat.tsv`
2. Add missile data to `assets/txtdata/missiles/misdat.tsv` if needed
3. For binary mods: implement in `Source/spells.cpp`, add to `Source/tables/spelldat.h`

### Adding a New QoL Feature
1. Create file in `Source/qol/`
2. Hook into game loop at the appropriate `GameLogicStep`
3. Add to `Source/CMakeLists.txt`
4. Add UI elements in `Source/panels/` if needed

### Adding a New Lua Event
1. Declare in `Source/lua/lua_event.hpp`
2. Implement dispatch in `Source/lua/lua_event.cpp` using `CallLuaEvent`
3. Call from the game logic location where the event should fire
4. Document for mod authors

---

## Key Files for Quick Reference

| Purpose | File(s) |
|---|---|
| Game entry point | `Source/diablo.cpp` |
| Game loop & state | `Source/diablo.h`, `Source/diablo.cpp` |
| Player data | `Source/player.h` |
| Monster data | `Source/monster.h` |
| Item system | `Source/items.h`, `Source/items.cpp` |
| Spell system | `Source/spells.h`, `Source/spells.cpp` |
| Dungeon generation | `Source/levels/drlg_l1.cpp` through `drlg_l4.cpp` |
| Networking | `Source/msg.h`, `Source/multi.h`, `Source/dvlnet/` |
| Lua events | `Source/lua/lua_event.hpp` |
| Lua modules | `Source/lua/modules/*.cpp` |
| Game data (TSV) | `assets/txtdata/**/*.tsv` |
| Data table headers | `Source/tables/*.h` |
| QoL features | `Source/qol/*.cpp` |
| Input handling | `Source/controls/plrctrls.cpp` |
| Rendering | `Source/engine/render/*.cpp` |
| Build config | `CMakeLists.txt`, `vcpkg.json` |
| Tests | `test/*.cpp` |
