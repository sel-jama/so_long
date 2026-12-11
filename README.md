# So Long

[Read the level](#read-the-level) · [Play](#play) · [Level validation before rendering](#level-validation-before-rendering) · [Runtime model](#runtime-model)

![A player crossing the sample level, collecting the diamond and reaching the door](docs/sample-map.gif)

*The route through [map.ber](maps/map.ber), illustrated with the game’s [own sprites](textures/).*

## Read the level

~~~text
1111111111111
1P0000C00E101
1111111111111
~~~

Start at `P`. Move right along the floor (`0`), collect the diamond (`C`), then reach the door (`E`). The walls (`1`) enclose the level. [valid_path.c](valid_path.c) checks reachability before play begins.

## Play

Build on macOS with MiniLibX, Make, and a C compiler. Run from the repository root, then use the arrow keys.

~~~sh
make
./so_long maps/map.ber
~~~

## Level validation before rendering

The parser reads a rectangular grid, checks allowed tile types and the surrounding walls, and verifies the player, exit, and collectibles. Reachability is evaluated on a copy of the map with recursive flood fill. It visits neighboring floor cells and checks the remaining collectible and exit state afterward. Using a copy preserves the original tiles for rendering and movement. [Validation](check_map_valid.c) · [Flood fill](valid_path.c)

## Runtime model

The game structure stores the map, player coordinates, collectible count, move score, and MiniLibX resources. Display functions map tile types to XPM images. Movement functions examine the target tile before changing state. Collecting an item updates the map and count, while exit handling depends on the collectible state. Direction-specific sprites communicate movement.

| Responsibility | Implementation |
| --- | --- |
| Program setup and argument handling | [so_long.c](so_long.c) |
| Grid checks | [checker_map.c](checker_map.c), [check_map_valid.c](check_map_valid.c) |
| Drawing and tile images | [display_game.c](display_game.c), [textures/](textures/) |
| Moves, pickups, and exit | [move_player.c](move_player.c), [move_player_utils.c](move_player_utils.c) |
| Shared state | [so_long.h](so_long.h) |

### Toolchain and smoke checks

The code is C with a bundled Libft and line reader. The macOS Makefile links MiniLibX, OpenGL, and AppKit. Install MiniLibX where the compiler can find its header and library.

Launch the supplied map, move into a wall, then cross the collectible and reach the door. A blocked move should preserve the player’s cell. A map with an unreachable collectible should fail during validation. The demonstration above is an illustration assembled from the repository’s map and sprites rather than a recording of the executable.
