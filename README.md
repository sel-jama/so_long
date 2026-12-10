# So Long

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
