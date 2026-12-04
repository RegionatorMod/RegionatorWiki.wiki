# Console Commands

Launch options and console commands for troubleshooting and tuning. None of these are needed for
normal play.

## Switches

Two switches turn off Regionator's workarounds for vanilla bugs, in case one misbehaves after a
game update. They only work as launch options (in Steam, **Properties > Launch Options**), and
can be joined with a comma:

```text
-dpcvars=Regionator.FixFlatRoofSnap=0,Regionator.FixLeftoverMachineEffects=0
```

| Switch | Default | What it does |
|---|---|---|
| `Regionator.FixFlatRoofSnap` | 1 (on) | Stops blueprint holograms vanishing at the side of a Flat Roof. |
| `Regionator.FixLeftoverMachineEffects` | 1 (on) | Removes the smoke some machines leave behind when dismantled. |

## Blueprint switches

This one also works in a running game. Type it in the console, for example
`Regionator.Blueprints.AutoConnect 0`. It can be set as a launch option or in `Engine.ini` under
`[ConsoleVariables]` as well.

| Switch | Default | What it does |
|---|---|---|
| `Regionator.Blueprints.AutoConnect` | 1 (on) | Regionator's [Auto-Connect](Blueprints-And-Cost#auto-connect) help for Moves, Copies and blueprints: open ends line up with free connections and join. 0 leaves only the game's own Auto-Connect. A [Move](Move) still reconnects to what the originals were connected to. |

In [multiplayer](Multiplayer) the player placing the hologram decides whether it lines up, and the
host decides whether the ends are joined.

## Performance settings

The speedups below are on by default. If one misbehaves, it can be turned off
without losing the others. These are read once at launch, so set them as launch options, the same way
as the switches above, or in `Engine.ini` under `[ConsoleVariables]`. Changing them in a running
game does not work.

```text
-dpcvars=Regionator.Optimizations.Holograms=0
```

| Setting | Default | What it does |
|---|---|---|
| `Regionator.Optimizations` | 1 (on) | All of the four below. 0 turns them all off. |
| `Regionator.Optimizations.Holograms` | 1 (on) | Faster pick-up and smoother previews of large holograms. Also decides whether saving a large blueprint writes its lightweight file (see below). |
| `Regionator.Optimizations.Placement` | 1 (on) | Faster placing of large Moves, Copies and blueprints. |
| `Regionator.Optimizations.Dismantle` | 1 (on) | Large dismantles, and hovering a large placed blueprint, without freezing. |
| `Regionator.Optimizations.Lookups` | 1 (on) | Faster lookups behind all of the above. |
| `Regionator.Optimizations.MinBuildings` | 50 | The size from which the speedups apply, a saved blueprint gets its lightweight file, and a [dismantle](Dismantle) runs in the background. |
| `Regionator.Optimizations.Placement.MinToSkipEffects` | 100 | The size from which a placement skips the game's build effect. 0 keeps it, and so does turning `Regionator.Optimizations.Placement` off. |
| `Regionator.Optimizations.Dismantle.MinToSkipEffects` | 100 | The size from which a dismantle skips the game's dismantle effect. 0 keeps it, and so does turning `Regionator.Optimizations.Dismantle` off. |
| `Regionator.Optimizations.Dismantle.MinToUnequip` | 500 | The size from which a dismantle puts the build gun away. 0 never does. |

In [multiplayer](Multiplayer) only the host's values count, except
`Regionator.Optimizations.Dismantle.MinToUnequip`, which is each player's own.

### Lightweight files

Saving a blueprint of `MinBuildings` or more with `Regionator.Optimizations.Holograms` on writes a
lightweight file beside it, `Regionator/Lightweights/<name>.bin`, which lets its holograms and
placements load faster. With the switch off, or below `MinBuildings`, no file is written, and if a
blueprint of the same name had one, that file is deleted, since it described the blueprint just saved
over. Files kept for older versions of Regionator are left alone. Such a blueprint loads whole
until the switch is on again, and then its next hologram or its next save writes the file.

## Log detail

For a more detailed log, type `log LogRegionator Verbose` in the console. Switch it back with
`log LogRegionator Log`. The log is at `%LOCALAPPDATA%\FactoryGame\Saved\Logs\FactoryGame.log`.
