# Trofers (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Trofers in the game](./docs/cover.webp)

![closeup](./docs/closeup.webp)

![picker](./docs/picker.webp)
<!-- /pictures -->

Mobs a player kills can drop a trophy that shows the mob. Put it on show. Some trophies give a small reward when you right click them.

Unofficial Marrow port of [Trofers](https://github.com/ochotonida/trofers) by ochotonida (MIT). Not made by, endorsed by, or affiliated with the upstream author. Built for Marrow 0.3.18 and Minecraft 26.4.1. Client and server both need it.

## What it does

- Six trophy bases (small, medium and large pillars and plates) in their own creative tab.
- Every vanilla mob upstream covers has a trophy. A mob killed by a player drops it with a chance of 1 in 1000. At most one trophy per kill. Looting does not change the chance, as upstream.
- A broken trophy drops as the same trophy, also in explosions. In creative nothing drops, as upstream.
- Right click plays the trophy's sound. Allay, bat, blaze, chicken, dolphin, enderman, fox, magma cube, pufferfish, shulker and slime trophies also give a reward, then wait as long as upstream does. Placing a trophy starts the wait, so breaking and placing gives nothing extra.
- A creative player right clicks a base to pick its trophy, with a search field.
- Data packs can add trophies, mob drops and advancement drops in upstream's folders (`data/<namespace>/trofers/trophies`, `entity_drops` and `advancement_drops`) and format. The mod itself brings no advancement drops, as upstream.

With a command: `/give @s trofers:small_pillar[custom_data={trofers_trophy:"trofers:allay"}]`. The item gets its name and colours once it has been placed and broken.

## Options

`trophy_chance` (0.001), `enable_advancement_drops` (true), `enable_trophy_loot` (true), `enable_trophy_effects` (true): in the settings screen, or `config/trofers.bcfg` on a dedicated server.

## Different from upstream

See `PARITY.md`. The main ones: mobs on trophies show in their normal variant (no weaponsmith villager, no enderman holding TNT), the item in the inventory shows the coloured base without the mob, and the middle mouse button gives a plain base.

## Install

In the Marrow launcher, or `marrow add trofers`.

## Status

Its in-game test, [`tests/e2e/trofers.json`](./tests/e2e/trofers.json), passes in the real Minecraft 26.4.1.

On peaceful difficulty the trophies of monsters show an empty base, a fault in Marrow 0.3.18 ([#1955](https://github.com/MarrowMC/marrow/issues/1955)).

## Better than the original

- A trophy file whose `display` leaves out `scale` shows at size 1, as upstream's own notes say. Upstream reads 0 there and shows nothing.
