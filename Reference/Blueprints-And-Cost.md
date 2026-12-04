# Blueprints and Cost

[Move](Move), [Copy](Copy) and [Save Blueprint](Save-Blueprint) all work through a normal game
blueprint, the same kind the Blueprint Designer makes. This page covers what it carries and what
it costs.

## Cost

A blueprint costs its buildings' build cost plus the machines' power shards and Somersloops, so a
copy keeps its overclock. Belt items are never included. A Move is free; a Copy and a placement
from the blueprint menu pay the full cost each time. [Auto pillars](Auto-Pillars) add the cost of
their extra pieces. Under the game's No Build Cost, or Regionator's **No build cost**, placing a
blueprint costs nothing. Under **No item cost**, its power shards and Somersloops are free. See
[Creative Options](Creative-Options).

## Include items in Blueprint

**Mods > Regionator > General > Include items in Blueprint** (off by default) also saves what
machines and containers hold, and adds those items to the cost. A Move always carries contents,
whatever this setting.

Blueprints and Copies never hold fluid.

## Auto-Connect

With the game's Auto-Connect on, a blueprint hologram whose open belt, pipe, hypertube or track
end comes within 1.5 m of a matching free connection shifts so the two meet exactly and join. This
works for every blueprint, Moves and Copies included, but not while the hologram is locked. Machine,
container, splitter and lift ports placed this way are joined too, which the game alone does not
do. `Regionator.Blueprints.AutoConnect 0` turns this off; see [Console Commands](Console-Commands).

## SnapOn

Splitters and mergers snapped on with SnapOn keep feeding their machines when copied. Blueprints
saved with an older version of Regionator, or with the Blueprint Designer, may not: save them again
with Save Blueprint. Checked with SnapOn 1.4.2.

## Floor holes

Floor holes in a Move, Copy or blueprint show in the hologram, and each one fits the foundation
it is placed on, as a hole built by hand does. A lift through the hole follows it. A hole whose own
foundation is part of the blueprint keeps its shape.

## Large blueprints

Thousands of buildings can be picked up, previewed and placed without freezing the game, and the
progress bar follows the work. Placing the same blueprint again, like building rows of Copies,
brings up the next hologram quickly.

Blueprints of 100 or more buildings, Moves and Copies included, are placed without the game's
build effect, so they go up faster. These sizes can be changed; see [Console Commands](Console-Commands).

A saved blueprint of 50 or more buildings that holds foundations, walls or other building
pieces gets a lightweight file beside it that speeds up its
loads. `Regionator.Optimizations.Holograms` decides whether it is written; see
[Console Commands](Console-Commands#lightweight-files).
