# Regionator HUD

The HUD is the mod's on-screen readout. It shows what the tool is doing right now.

<img alt="The Regionator HUD with the mode badge, the region's size and building count, the refund estimate and the key hints" src="https://raw.githubusercontent.com/RegionatorMod/RegionatorWiki/main/images/pages/hud.png" width="600" loading="lazy">

## While shaping a region

- **Badge**: the current mode, in its own color.
- **Chips**: the region's shape and size, and how many buildings and types it holds. Also how many
  are marked as [auto pillars](Auto-Pillars) or removed by the [type filter](Type-Filtering).
- **Estimate**: what confirming would do, for example the refund and where it goes. Warnings show
  here in amber.
- **Keys**: the keys you can use right now, for keyboard or controller.

## During an operation

While a dismantle is held, or a Move or Copy is placed, the HUD shows the cost or refund and
where it goes. Long operations show a progress bar. Once you confirm a Move or Copy, the region
is cleared away and the HUD shows "Writing blueprint" until the hologram comes up.

One panel shows at a time, titled with the mode's name, and it keeps the same width. Under the
title, a line says what the operation is doing and another gives its count or result. When a
[dismantle](Dismantle) finishes, buildings the game left standing are counted apart from the ones
removed.

Position and size are set under **Mods > Regionator > HUD**; see the
[Options Reference](Options-Reference).
