# Dismantle

Hands your selection to the game's own dismantle tool, with the refund shown before you fire.

## How to use it

1. Pick **Dismantle**, draw a [region](Regions), confirm.
2. The game's dismantle tool comes up holding the selection, and the [HUD](Regionator-HUD) shows
   the refund and where it will go. Above 3000 buildings the refund is not estimated, but you
   still get it.
3. Fire to dismantle, or use secondary fire to cancel.

<img alt="Confirming a region over a factory, reading the HUD and dismantling it" src="https://raw.githubusercontent.com/RegionatorMod/RegionatorWiki/main/images/pages/dismantle.webp" width="800" loading="lazy">

## Notes

- The game's multi-select keys still add or remove buildings before you fire.
- A belt or power line the region touches is dismantled whole, even the part outside it.
- Refunds go to [targeted containers](Container-Targeting), then your inventory, then a dismantle
  crate. [Upload Slot Fill](Upload-Slot-Fill) can send them to your Dimensional Depot upload slots
  first.
- Vehicles (trucks, tractors, explorers, drones, trains) are selected too. Only Dismantle selects
  them; leave them out with the [type filter](Type-Filtering).
- With the [Creative Options](Creative-Options) on, the refund leaves out the build cost, what the
  buildings held, or both.
- When it finishes, the HUD counts buildings the game left standing apart from the ones removed.
- Buildings that a [Move](Move), [Copy](Copy) or [Save Blueprint](Save-Blueprint) is still working
  on cannot be dismantled until it finishes.

## Large dismantles

Dismantles of 50 buildings or more run in the background, and the HUD shows progress. The
dismantle tool stays in hand, free to use. Fire another dismantle meanwhile and it waits its turn.
A dismantle also waits for your own [Move](Move), [Copy](Copy), [Replace](Replace),
[Save Blueprint](Save-Blueprint), [Fill Inputs](Fill-Inputs) or [Clear Items](Clear-Items), or a
blueprint you are still placing, to finish.

- From 100 buildings, the game's dismantle effect is skipped.
- From 500 buildings, the build gun is put away while the dismantle runs.
- Once started, a dismantle runs to the end, with the targeted containers it started with.
- The game's own dismantle of a placed blueprint works the same way.

These sizes can be changed; see [Console Commands](Console-Commands).

## Dismantle limit

The game caps how many buildings one dismantle can hold. **Dismantle limit** in the Mods menu sets
that cap, from 100000 to 1000000, for the game's own dismantle tool too. With Infinite Dismantle
installed, Regionator's limit is used.
