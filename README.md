# so_long

A small 2D top-down game written in C with the **MiniLibX** graphics library,
built as part of the 42 İstanbul curriculum.

The player moves through a map, collects every item, and then escapes through the exit.
The map is loaded from a `.ber` file and checked thoroughly before the game starts.

## Gameplay

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move up, left, down, right |
| `ESC` or closing the window | Quit the game |

- Walls block movement
- Every move is counted and printed to the terminal
- The exit only works after all collectibles are picked up

## Maps

Maps are plain text files with the `.ber` extension, built from five characters:

| Character | Meaning |
|---|---|
| `1` | Wall |
| `0` | Empty floor |
| `P` | Player start position |
| `C` | Collectible |
| `E` | Exit |

Example:

```
1111111111111
10010000000C1
1000011111001
1P0011E000001
1111111111111
```

## Map validation

Before the game opens, the map must pass these checks, otherwise the program prints
`Error` with an explanation and exits:

- The file has a `.ber` extension
- The map is rectangular
- The map is fully surrounded by walls
- It contains only `0`, `1`, `P`, `C` and `E`
- There is exactly one player, exactly one exit and at least one collectible
- **Every collectible and the exit can actually be reached.** This is checked with a
  **flood fill** algorithm: starting from the player, it marks every reachable tile on a copy
  of the map, then confirms that all collectibles and the exit were marked.

The `maps/` folder contains over 50 test maps covering each of these error cases
(wrong characters, missing walls, unreachable items, non-rectangular shapes, wrong extensions, etc.).

## Build & run

The project uses [MiniLibX](https://github.com/42Paris/minilibx-linux), which must be placed in
a folder named `mlx` at the root of the project. On Linux it also needs the X11 development libraries.

```bash
make
./so_long maps/map2.ber
```

## Project structure

```
so_long.c        # entry point, window setup and event hooks
map_parse.c      # reading the .ber file (using get_next_line)
map_functs.c     # map helper functions
map_control.c    # character, wall and element-count checks
reach_map.c      # flood fill reachability check
draw.c           # rendering the map with textures
moves.c          # movement, collecting items and winning
end.c            # freeing memory and closing the game
textures/        # .xpm images for walls, floor, player, items and exit
maps/            # valid and invalid test maps
inc/gnl/         # get_next_line, used to read the map file line by line
```

## Author

**staylan**, 42 İstanbul
