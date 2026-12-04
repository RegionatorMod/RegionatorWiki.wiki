# Upload Slot Fill

Send dismantle refunds straight to your Dimensional Depot upload slots, so they reach the depot
without a trip to a container.

Off by default.

## How to use it

1. Open your inventory and tick **Fill upload slots from refunds** in the Dimensional Depot
   panel, under the game's **Take from** row.
2. Pin the items you want uploaded first, and put them in order.
3. Dismantle as usual, with Regionator's [Dismantle](Dismantle) or the game's own dismantle tool.

Refunds fill the upload slots first. What is left goes to [targeted
containers](Container-Targeting), then your inventory, then a crate.

## Pin order

Drag a pinned item above or below another to reorder the pins. On a controller, select a pinned
item, press `Y` to pick it up, move it with the D-pad, and press `Y` again to put it down. Pinning
and unpinning stay the game's own pin button.

When a refund is shared out, pinned items try the free slots first, in the order the list shows
them. Other items follow in the order the refund hands them out.

## Keeping the slots moving

Only items the depot takes go in, and only as many as will upload in time. Uploaders anywhere on
the map that send the same items to the depot are counted, so refunds only fill the room that is
left.

At each dismantle the slots are tidied first:

- Part stacks of one item are joined.
- Stacks that will upload in full move to the front, so they finish and free their room. Stacks
  that would stall move to the last slots.
- The part of a stack that would stay stuck goes back to your inventory, if it has room. Items
  your dismantle stack limit would throw away stay in their slot.

Nothing is taken out of a slot to make room for a refund, and nothing in a slot is thrown away.

## Known edge cases

Each of these can leave a slot waiting for the depot to have room. Nothing is lost.

- **An empty train, drone or truck feed** counts as sending nothing, so its next delivery can take
  the room a refund used.
- **A very long feed**, past about 24 buildings or 500 belts, is not counted for items found only
  further back than that, nor past a splitter or merger the game built as a lightweight.
- **A full train, drone or truck feed** counts at full rate, so tidying may send back items that
  would have uploaded.
- **A slot that stopped** because the depot was full of its item may wait until the depot has
  room again.

## Notes

- **Enable Dimensional Slot Fill**, under **Mods > Regionator > Dismantle**, hides the checkbox
  and turns the feature off. The checkbox keeps its tick for when you turn it on again.
- In multiplayer each player's own checkbox applies to their own dismantles.
