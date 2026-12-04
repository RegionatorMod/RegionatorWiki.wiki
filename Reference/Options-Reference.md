# Options Reference

All options are in the game's Mods menu under **Regionator**. Every option applies immediately,
including from the pause menu.

| Section | Option | Default | What it does |
|---|---|---|---|
| General | Enable auto pillars | Off | Mark buildings while saving a blueprint or copying; when the blueprint is placed, the marked columns reach down to the ground or a floor and are built with it. See [Auto Pillars](Auto-Pillars). |
| General | Include items in Blueprint | Off | Blueprints written by Move, Copy and Save Blueprint keep machine and container contents; see [Blueprints and Cost](Blueprints-And-Cost). |
| General | Snap rotation to highlighted building | On | While you place the first corner of a box, the region turns to match the building you aim at; aim away and it returns to your own rotation. See [Regions](Regions). |
| General | Selection limit | 35000 | How many buildings one selection can hold, from 1000 to 1000000. In multiplayer the host setting applies. |
| General | Dismantle limit | 100000 | How many buildings the game's dismantle tool can hold at once, from 100000 to 1000000. Used even with Infinite Dismantle installed; see [Dismantle](Dismantle). In multiplayer the host setting applies. |
| General | Selection volume limit factor | 500 | The largest space one selection can cover, as the side of a cube in meters, from 100 to 10000. In multiplayer the host setting applies. |
| General | Auto pillar limit | 5000 | The most buildings [auto pillars](Auto-Pillars) can add to one placed blueprint, from 100 to 100000. Raise it for very tall builds. In multiplayer the host setting applies. |
| One per mode | Enable [mode] | On | Offer the mode when the build-mode key cycles the tool modes. At least one mode stays enabled. |
| Dismantle | Enable Dimensional Slot Fill | On | Show the **Fill upload slots from refunds** checkbox in the depot panel of your inventory. Off hides it and turns [Upload Slot Fill](Upload-Slot-Fill) off; the checkbox keeps its tick. |
| Save Blueprint | Replace a blueprint of the same name | Off | When the name is taken by a blueprint Regionator saved, write over it instead of adding a number. The switch in the save dialog sets this too. A replaced blueprint cannot be restored. See [Save Blueprint](Save-Blueprint). |
| Move | Save each Move as a blueprint | Off | Keep one blueprint per Move under **Regionator > Move History**, named by the time it was made. Its machines are empty unless Include items in Blueprint is on. |
| Move | Start at origin | Off | Every Move begins locked with its buildings exactly on the originals, where [Snap to Origin](Snap-To-Origin) puts it. |
| Copy | Save each Copy as a blueprint | Off | The same, under **Copy History**. |
| Copy | Start at origin | Off | The same, for every Copy; after each placement the next copy starts where the last one was placed. |
| Custom swatches | Enable custom swatches | On | Show the **Regionator** tab in the customizer and the **+** button in Replace. Buildings already painted keep their colors. In multiplayer the host turning it off turns it off for everyone. See [Custom Swatches](Custom-Swatches). |
| Custom swatches | Minimum roughness | 0 | The smoothest a Metal swatch paints, from 0 (a mirror) to 100 (fully rough), in steps of 1. Smoother swatches paint at this value. In multiplayer the host setting applies. |
| HUD | Show the panel | On | Show the [Regionator HUD](Regionator-HUD) that reports what the tool is doing. |
| HUD | Position | Top Center | Where the HUD sits: nine named spots, or Manual (set by the two sliders below). |
| HUD | Horizontal position, Vertical position | Follow Position | Percent across and down the screen: 0 is the left edge or the top, 100 is the right edge or the bottom. |
| HUD | Size | 5 | How large the HUD and its text are, from 1 to 10. |
| Creative | No build cost | Off | Build for free, and get no build cost back when dismantling, like the game's own No Build Cost. Achievements stay on. In multiplayer the host must turn it on too. See [Creative Options](Creative-Options). |
| Creative | No item cost | Off | Power shards and Somersloops are free in blueprints and Replace, and lost when taken out. Dismantling refunds the build cost but not what buildings hold. Fill inputs fills for free, and Clear items destroys what it picks up. In multiplayer the host must turn it on too. |

## Notes

- The four limits have a number box beside the slider for exact values.
