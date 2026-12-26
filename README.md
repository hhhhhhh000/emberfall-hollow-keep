# Emberfall — The Hollow Keep

[![make.fun](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![rank](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/hhhhhhh000/emberfall-hollow-keep/rank.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![reward](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/hhhhhhh000/emberfall-hollow-keep/reward.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)

Open **game/index.html** directly in a desktop browser. The entire game runs locally with no server, build, libraries, downloads or network access.

Clear two randomized nine-room floors. Follow the pulsing purple diamond on the minimap to the **Iron Sentinel** in Floor 1 (*The High Keep*). Defeating it unlocks the glowing Descent Stairs—step onto them or press Enter to enter Floor 2 (*The Deep Vault*) with restored health and mana while keeping your levels, equipment, satchel, and gold. Vanquish the **Hollow Sentinel** to reclaim the Keep.

Watch for dotted crimson aim lines and expanding shockwave rings. Arcane Seers and both Sentinels telegraph ranged volleys and ground slams before unleashing them, and both bosses widen their spread below half health. Flickering amber and blue braziers distinguish the two floors. All cues are visual and the game runs completely offline with zero external assets.

## Features

- Two procedural floors (*The High Keep* and *The Deep Vault*) with interconnected stone chambers, corridors, tile variations, solid pillars, and rhythmic telegraphed spike traps
- Dynamic torchlight vignette, animated flickering braziers with rising embers, and raycast fog of war (unexplored, remembered, and live sight radius)
- Smooth hero controls with WASD/Arrow movement, mouse-cursor aiming, sweeping sword slashes (with crits and mana restore), and mana-powered Ember Bolt splash spells
- Distinct monster roster with tailored AI: Skeletons, hopping Slimes, flanking Goblins, kiting Arcane Seers, and multi-phase Iron Sentinel and Hollow Sentinel boss fights
- Rich combat feedback including hit flashes, screen shake, particle bursts, floating damage/heal numbers, enemy health bars, and a dedicated Boss Health Bar
- Glowing rarity-tiered loot drops (gold, Crimson Vials, Azure Phials, blades, armor shields, and arcane relics), interactive hotbar & expandable 12-slot inventory grid with tooltips, and XP/level progression
- Live minimap tracking explored rooms, hero position, visible foes, glowing loot, descent stairs, and the boss chamber
- Start overlay rendered over the live animated dungeon plus Game Over and Victory run-summary screens

## Controls

| Input | Action |
| --- | --- |
| Enter, Space, or click button | Begin run, descend after Floor 1 boss, or replay |
| WASD or Arrow keys | Move through chambers and corridors |
| Mouse cursor | Aim sword slashes and Ember Bolts |
| Left click or J | Directional Ember Slash (cleaves foes, restores mana on hit) |
| Space, K, or Right click | Cast Ember Bolt (15 mana, explodes with splash damage) |
| E (or walk over) | Collect nearby gold and glowing loot |
| Q or click hotbar / 1–6 | Drink a Crimson Vial (+45 HP) or use/equip a satchel slot |
| I | Toggle the Equipment & Satchel inventory panel |

Hold an attack key or mouse button to swing or cast continuously. Mana regenerates passively and increases with arcane relics. Equipped weapons, shields, and relics boost Attack, Defense, Max Health, Spell Power, and Mana Regeneration. Leveling up increases all core stats and restores full health and mana.

## Source guide

The inline script in **game/index.html** uses vanilla JavaScript and the HTML5 Canvas 2D API with zero dependencies.

- **generateFloor / carveCorridor / populateRooms** build connected multi-room dungeons, pillars, spike traps, braziers, loot, and encounters with BFS reachability checks.
- **updateVisibility / hasLineOfSightTiles / moveWithCollision** compute tile fog of war, line of sight, and corner-sliding collision.
- **updateHero / updateEnemies / performSwordSlash / performSpellCast** drive movement, melee arcs, splash spells, monster AI, telegraphed volleys, boss slams, XP, and loot.
- **buildTileAtlas / renderDungeon / drawEnemies / drawTorchLights / drawTorchVignette** render procedural stone masonry, character art, particles, and animated torchlight.
- **refreshHud / renderMinimap / renderInventoryUI** manage health/mana/XP bars, boss bar, live minimap, equipment slots, and interactive inventory grid.

## Reproduce the submission

From this directory with Node 22.18 or newer, run the following in a POSIX shell.

```sh
out=$(mktemp -d)
MAKEFUN_OUTPUT_DIR="$out" node main.ts
ls "$out"
```

The output contains the game, four Chromium screenshots and the dossier generated by the official make.fun library. No package installation is needed.

![Combat in the Hollow Keep](screenshots/1-cover.png)

