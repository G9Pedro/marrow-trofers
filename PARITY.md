# Parity with Trofers 590a2e44

Upstream: https://github.com/ochotonida/trofers

| Upstream | Here |
|---|---|
| Six trophy bases, shapes, facing, waterlogging, hardness 1.5, pickaxe, fire resistant items | Same |
| Trophy data kept in a block entity | Saved by position with the world; the SDK gives mod blocks no block entity |
| Entity drops from data packs, `killed_by_player` and `random_trophy_chance` | Same. A file with any other loot condition is left out and logged (no operation runs loot conditions) |
| Each matching `entity_drops` file can give its own trophy | The first that succeeds; one trophy per kill. The bundled data has one entry per mob |
| Chance 0.001, loot and effect switches | Same (`trophy_chance`, `enable_trophy_loot`, `enable_trophy_effects`) |
| Advancement drops from data packs and their switch (none bundled) | Same (`enable_advancement_drops`). The conditions `trofers:advancement_drops_enabled` and `trofers:random_trophy_chance` are read; a file with another is left out and logged |
| Trophy names, colours, tooltip lines | Written onto the item and the placed block |
| Changes of a data pack apply to existing trophies | Placed trophies: yes. Items: name and colours update when placed and broken |
| Mob shown with its `entity.tag` (30 of the bundled trophies) | Mob shown in its normal variant: `Gpu.world_entity_draw` takes a type only |
| Item shown on a trophy, fixed, spinning, tumbling | Same size and height |
| Tumbling mobs turn about three axes; mobs can be tilted about x and z | Two axes, about the mob's feet instead of its middle; only the y turn: mobs take yaw and pitch only. No bundled trophy tumbles |
| Items on trophies lit like the block | Drawn at full light (the draw call takes a light level, not read here) |
| Inventory and hand icon shows base and mob | Coloured base only: no operation adds a mob to an item model |
| Right click: sound to players in range, loot table rolled above the trophy, mob effect, wait with message | Same. The wait counts while the chunk is loaded |
| Redstone | Upstream has none, so none here |
| Creative picker: grid of trophy items with search | List of names with search |
| Middle mouse button gives the trophy with its data | Gives the plain base: no operation sets the picked item with components |
| `/clone` and structure blocks copy the trophy with the block | The copy is an empty base: the trophy is saved by position |
| Every trophy in view is drawn | The game draws at most 256 mobs a frame for all mods together; a client is told about at most 1024 trophies |
| Picker search ignores case in every language | Ignores case for the letters A to Z only |
| Each trophy block entity ticks | Waits are counted each tick. Every half second all placed trophies are checked, and changes are sent to players |
| Creative break drops nothing | Same |
| Pistons cannot move it | Same |
| Trophies for Ad Astra, Alex's Mobs, Quark, Tinkers' Construct, Thermal | Left out: those mods are not on Marrow |
| Mod creative tab icon: a panda trophy | The first trophy base |

## Better than the original

| What | Proof |
|---|---|
| `display` without `scale` shows at size 1, not 0 | `DisplayInfo.CODEC` defaults `scale` to `0D`; test "a trophy file is read with upstream's defaults" |
