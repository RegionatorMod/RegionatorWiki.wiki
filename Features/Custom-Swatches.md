# Custom Swatches

Save your own colors in a **Regionator** tab of the game's customizer, and paint with them like any
swatch. Each swatch has a Primary and Secondary color and a finish, and you can keep up to 10,000.

Custom swatches are on by default. Switch them off under **Mods > Regionator > Custom swatches >
Enable custom swatches**.

## How to use it

1. Open the customizer and pick the **Regionator** category.
2. Click the **+** tile. A new swatch of your current Custom color is added, and its editor opens.
3. Pick its colors and finish, give it a name, and click **Apply**.
4. Click a swatch to paint with it. Your own Custom color in the game's swatches is kept.

The search box in the heading finds swatches by name.

## Editing

Hover a swatch for its **Edit** and **Delete** buttons (`Y` and `X` on a controller), or
right-click it to edit it. The editor opens under the swatch:

- **Primary** and **Secondary**: pick each color with the color picker, or type it as RGB or hex.
  Link them to paint both in Primary's color, or swap them.
- **Finish**: Default, Matte, Shiny or Metal. Metal paints in the swatch's own colors, and its
  **Roughness** goes from a mirror at 0 to fully rough at 100.
- **Repaint on edit**: buildings painted with the swatch take its new colors and finish whenever
  you edit it.
- **Copy** and **Paste** carry colors and a finish from one swatch to another. **+ New** saves
  your changes as a new swatch and leaves this one as it was.

To delete or export several at once, click **Select** and pick them, or `Ctrl` + click one and
`Shift` + click to take in all those in between (on a controller, click **Select**, then `A` selects or unselects).

## In Replace

[Replace](Replace)'s color palette offers your swatches too. Its **+** opens your swatches to
make, edit or pick one.

## Sharing

**Export** copies your swatches (the selected ones, when some are) to the clipboard as a code
starting with `RGSW1:`. A friend pastes it with **Import > From clipboard**. Imported swatches are
added after yours, and one with the same colors, finish and name as a swatch you already have is left out.

**Import > From values** takes a list of colors you type or paste, one swatch per line:

```text
#ff0000, #00ff00, #0000ff
Rusty: #8a3b12 / #2b2b2b metal 0.5
Cream: 240 230 200 matte repaint off
Neon: 2.5 0.2 2.0 shiny
```

- **Colors**: hex (`#f00`, `#ff0000`), RGB from 0 to 255 (`255 0 0`), HSL (`120 100% 50%`), the
  game's own values with a decimal point (`2.5 0.2 0`), or a color name (`teal`).
- **Two colors** on a line are one swatch, Primary then Secondary. Three or more make a swatch
  each. A line with a name or a finish is one swatch; a `/` between its colors is optional.
- **A name** goes before a `:`. A finish (`default`, `matte`, `shiny`, `metal`) can follow, with a
  roughness from 0 to 1 after `metal`. Add `repaint off` to turn off Repaint on edit.

## Each world has its own

Every world keeps its own swatches, and in multiplayer each player keeps their own. To use
swatches in another world, export them in one and import them in the other.

## Notes

- A host that turns off **Enable custom swatches** turns it off for everyone. Buildings already
  painted keep their colors.
- **Minimum roughness** in the Mods menu sets the smoothest a Metal swatch paints. In multiplayer
  the host's value applies.
- Removing Regionator is safe. Buildings keep their colors, and Metal ones switch to the default
  finish.
