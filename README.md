# So Long

> C · MiniLibX · 2D tile game

A small 2D game for the 42 curriculum. Navigate a tile map, pick up every collectible, and reach the exit.

![A route to the exit. Collect the diamond before stepping onto the exit tile.](docs/project-diagram.svg)

## Play a sample map

The checked-in Makefile targets macOS with MiniLibX. Install a C compiler, Make, and the macOS version of MiniLibX. Run from the repository root so the textures resolve.

~~~bash
make
./so_long maps/map.ber
~~~

Use the arrow keys to move.

## Map guide

| Tile | Meaning |
| --- | --- |
| `1` / `0` | Wall / walkable floor |
| `P` | Player start |
| `C` | Collectible |
| `E` | Exit |

A map needs a rectangular boundary of walls and a reachable route through the collectibles to the exit. See [`maps/`](maps/) for examples and [`valid_path.c`](valid_path.c) for the reachability check.
