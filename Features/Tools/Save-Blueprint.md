# Save Blueprint

Saves any region as a normal blueprint, without the Blueprint Designer.

## How to use it

1. Pick **Save Blueprint**, draw a [region](Regions), confirm.
2. Enter a name and description, and pick a color and icon.
3. Save. The blueprint is filed under **Regionator > Blueprints** in the blueprint menu.

<img alt="The save dialog with the name, description, color and icon choices" src="https://raw.githubusercontent.com/RegionatorMod/RegionatorWiki/main/images/pages/save_dialog.png" width="600" loading="lazy">

## A name already in use

As you type, the dialog tells you when a blueprint already has that name.

- **Keep both** saves under the next free number, such as "Wall 2".
- **Replace** writes over the blueprint of that name. It keeps its place in the blueprint menu
  and on your hotbar. The dialog fills in that blueprint's icon and color, and its description
  when yours is empty, unless you already changed them. The old blueprint cannot be restored.

The dialog remembers your last choice, so set it once and it stays (Mods > Regionator >
Save Blueprint > **Replace a blueprint of the same name**). Only blueprints Regionator saved can
be replaced. A blueprint made in the Blueprint Designer is never written over, so the new one is
saved under a number. Nor is one a player is placing from at that moment.

In multiplayer, other players get the replaced blueprint automatically.

## Notes

- The HUB and the Space Elevator are left out, since they can only be built once.
- With [Auto Pillars](Auto-Pillars) on, mark the pillars before you confirm.
- What a blueprint carries and costs is on [Blueprints and Cost](Blueprints-And-Cost).
- Save Blueprint unlocks the blueprint menu even before the blueprint milestone. Before removing
  the mod from such a save, untick **Enable Save Blueprint** in the Mods menu, then load the save
  and save it once. Otherwise the blueprint menu stays unlocked without the mod.
