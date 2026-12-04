# SE2LootAll

Space Engineers 2 prototype plugin: empty a container or backpack into your inventory in one click (or one key press).

## Before you run it

This is a prototype plugin, not part of the game. A plugin is code that runs inside Space
Engineers 2 with the same access to your PC as any program you start, and it is not signed or
checked by anyone. Only run it if you trust the person who gave you this zip, and back up any
save you care about first.

## Try it

1. Unzip anywhere.
2. Double-click `launch.cmd`. It finds Space Engineers 2 through Steam and starts it with the plugin.
   If it can't find Steam, run `.\find-game.ps1 -SteamDir "<folder containing steam.exe>"` once in PowerShell.
3. Load a **copy** of a world. Open a container or a backpack (F) and click the left-arrow (loot all) or right-arrow (deposit all) button between the two panels, or look at it and press **Shift+F**.

Prefer starting from Steam? Add this to the game's Launch Options instead:
`-plugins:"C:\full\path\to\SE2LootAll.dll"`

## What it does

- **Two buttons between the inventory panels**, in the gap the game already leaves there, so neither panel's layout changes. Both are styled like the game's small icon buttons, and results show as a game notice (how many stacks moved, or that the receiving side is full).
  - **Loot all** (tall, left arrow): moves every stack from the container/backpack you opened, plus every inventory the right panel shows as connected to it (the conveyor network when you open a port, drill, generator...), into your character's inventories. It follows the right panel's own filters (grid dropdown, connected-only toggle).
  - **Deposit all** (tall, right arrow, below loot all): the reverse. Everything in your character's inventories, tools included, goes into the container you opened first, then into the connected inventories. Each item only goes where the game would let you drag it.
- **Shift+F** while looking at a container or backpack: loots it without opening the screen. A notice says how many stacks moved and what was left (e.g. inventory full).
- Items move through the game's own transfer, so capacity, filters and access rules still apply.

## Keys

- Shift (+ the game's Use key, F) - loot the highlighted container/backpack - `lootModifier`

To rebind, create `keys.json` next to `SE2LootAll.dll`, e.g. `{"lootModifier": "Keyboard::Control"}`.

## Known limits

- Prototype: single player only.
- LOOT ALL takes from everything connected that the right panel shows - on a big ship that can be a lot (fuel, ice, ammo). Shift+F loots only the one container/backpack you look at, and doesn't work on conveyor ports, drills or junctions.
- Shift+F only takes over F on things that hold an inventory (containers, backpacks); sprinting into a control panel or LCD still opens it. Looting this way skips the game's rare-loot fanfare. On production blocks (reactor, O2/H2 generator) Shift+F once did nothing in testing - use the loot-all button there.
- Built against Space Engineers 2 4.0.0.3169 (Steam). A game update can break it.

## Logs

- Plugin: `%APPDATA%\SpaceEngineers2\LootAll\`
- Game: `%APPDATA%\SpaceEngineers2\Temp\Logs\` (search for "Plugin NOT loaded" if nothing happens)

## Third-party

Uses [Harmony](https://github.com/pardeike/Harmony) (`0Harmony.dll`), MIT licence - see
`0Harmony-LICENSE.txt`.

## Build from source

`run-game.ps1` builds, deploys a copy to `bin\Deploy` and launches the game.
`package.ps1` makes the shareable zip in `dist\`.
