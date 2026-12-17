*This project has been created as part of the 42 curriculum by bbalci and alterzi.*

# A-Maze-ing

[![CI](https://github.com/Bahadirbalci0/a-maze-ing/actions/workflows/ci.yml/badge.svg)](https://github.com/Bahadirbalci0/a-maze-ing/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Type checked: mypy strict](https://img.shields.io/badge/mypy-strict-2A6DB2)
![Style: flake8](https://img.shields.io/badge/style-flake8-4B8BBE)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

A maze generator, solver and interactive terminal viewer written in Python,
with no runtime dependencies. The generation engine is a standalone,
pip-installable package (`mazegen`), separate from the command-line application.

| Perfect maze (`PERFECT=True`) | Looped maze (`PERFECT=False`) |
|:---:|:---:|
| ![Perfect maze with its solution](docs/perfect.svg) | ![Looped maze with its solution](docs/looped.svg) |
| One single path between any two cells | Several routes, dead ends removed |

<sub>Both mazes are 20x15 with `SEED=42`. Green: entry, red: exit, cyan: shortest path.</sub>

## Features

- **Two maze types**: perfect mazes (spanning trees) and looped, Pac-Man-style
  boards.
- **Shortest path** computed with breadth-first search.
- **Reproducible**: the same seed and settings always give the same maze.
- **Embedded "42"**: a pattern of fully closed cells that the maze is carved
  around.
- **Interactive viewer**: regenerate, toggle the solution and change colours
  from the terminal.
- **Strict configuration parsing**: invalid input gives a precise error message
  and exit code 1, not a traceback.
- **Compact export**: one hexadecimal digit per cell.

## Quick start

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Bahadirbalci0/a-maze-ing.git
cd a-maze-ing
python3 a_maze_ing.py config.txt
```

The maze is written to `OUTPUT_FILE` and shown with this menu:

```
=== A-Maze-ing ===
1. Re-generate a new maze
2. Show / Hide the shortest path
3. Rotate the wall colours
4. Rotate the 42 pattern colours
5. Quit
```

The viewer needs a terminal with 256-colour support.

## Configuration

One `KEY=VALUE` pair per line. Empty lines and lines starting with `#` are
ignored.

| Key | Required | Description | Example |
|---|:---:|---|---|
| `WIDTH` | Yes | Width in cells (2–500) | `WIDTH=20` |
| `HEIGHT` | Yes | Height in cells (2–500) | `HEIGHT=15` |
| `ENTRY` | Yes | Entry cell `x,y`; `0,0` is the top-left corner | `ENTRY=0,0` |
| `EXIT` | Yes | Exit cell `x,y`; must differ from `ENTRY` | `EXIT=19,14` |
| `OUTPUT_FILE` | Yes | Path of the exported maze | `OUTPUT_FILE=maze.txt` |
| `PERFECT` | Yes | `True` for a perfect maze, `False` for loops | `PERFECT=True` |
| `SEED` | No | Non-negative integer for reproducible output | `SEED=42` |

The "42" needs at least 9x7 cells. Smaller mazes are generated without it and a
warning is printed. `ENTRY` and `EXIT` cannot be inside the pattern.

## Using `mazegen` as a library

```bash
pip install ./mazegen-1.0.0-py3-none-any.whl
```

```python
from mazegen import MazeGenerator

maze = MazeGenerator(width=20, height=15, perfect=True, seed=42).generate()

print(maze.solution)       # shortest path as N/E/S/W moves
print(maze.grid[0][0])     # walls of the top-left cell, 0-15
print(maze.count_loops())  # 0 for a perfect maze
```

The full API is described in [`mazegen/README.md`](mazegen/README.md).

## How it works

### Architecture

| Module | Responsibility |
|---|---|
| `mazegen/model.py` | Wall bitmasks, directions and the `Cell` type |
| `mazegen/generator.py` | Generation, loop creation and solving |
| `config_parser.py` | Reads and validates the configuration file |
| `maze_writer.py` | Exports the maze in hexadecimal format |
| `maze_display.py` | Renders the maze with ANSI colours |
| `a_maze_ing.py` | Entry point and interactive menu |

`mazegen` knows nothing about configuration files, output formats or terminals,
so it can be reused on its own.

### Data model

Each cell is a 4-bit integer in which a set bit is a closed wall:

| Wall | North | East | South | West |
|---|:---:|:---:|:---:|:---:|
| Value | 1 | 2 | 4 | 8 |

For example, `D` (`1101`) is open only to the east and `F` is fully closed.
Opening or closing a wall always updates both neighbouring cells.

### Algorithms

1. **Carving: randomized depth-first search.** Starting from the entry, the
   generator repeatedly moves to a random unvisited neighbour and backtracks when
   it is stuck. An explicit stack is used instead of recursion, so large mazes do
   not hit Python's recursion limit. The result is a spanning tree.
2. **Braiding (`PERFECT=False`).** Walls are opened at dead ends, preferably
   towards another dead end, so that one opening removes two. A wall is never
   removed if that would create a fully open 3x3 area.
3. **Solving: breadth-first search.** Every step has the same cost, so the first
   time BFS reaches the exit it has found a shortest path.

Carving and solving both run in time proportional to the number of cells.

### Output format

```
BD513D155515553D5553      one line per row, one hex digit per cell
...
C56D55456D555456C6C7
                          empty line
0,0                       entry
19,14                     exit
SEESS...                  shortest path
```

## Verification

The code passes `flake8` and `mypy --strict`, and the `pytest` suite in `tests/`
runs on every push. The generator was also checked separately on 2,400 mazes: 200 seeds for each of six sizes from 2x2 to 40x30, in both modes.

| Property | Perfect | Looped |
|---|:---:|:---:|
| Walls agree between neighbouring cells | all | all |
| Every cell outside the "42" is reachable | all | all |
| Independent loops | 0 | at least 2 (1 at 2x2) |
| Fully open 3x3 areas | 0 | 0 |
| Dead ends | expected | none, except the 2 pockets formed by the "42" |

Generating and solving the largest supported maze (500x500, 250,000 cells) took
about 1 second in perfect mode and 2 seconds in looped mode on a desktop PC.

## Development

```bash
python3 -m venv .venv && source .venv/bin/activate
make install      # flake8, mypy, pytest and build
```

| Command | Action |
|---|---|
| `make run` | Run with `config.txt` |
| `make debug` | Run under `pdb` |
| `make lint` | `flake8` and `mypy` |
| `make lint-strict` | `flake8` and `mypy --strict` |
| `make test` | Run the unit tests |
| `make build` | Build the `mazegen` wheel into `dist/` |
| `make clean` | Remove caches and build files |

## Team

Built by two students, using feature branches and pull requests. The work was
split along the package boundary so that both parts could progress independently.

| | Contribution |
|---|---|
| **Bahadır Balcı** ([@Bahadirbalci0](https://github.com/Bahadirbalci0), `bbalci`) | Command-line application and menu, configuration parser, hexadecimal export, terminal rendering, project tooling |
| **Alpaslan Terzi** ([@alpaslan-53](https://github.com/alpaslan-53), `alterzi`) | `mazegen` package: data model, generation and solving algorithms, packaging |

**What worked well:** the clear boundary between library and application, and
reviewing each other's pull requests. **What we would improve:** setting up
linting and packaging earlier.

## Resources

- [Jamis Buck: Maze Generation Algorithms](https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap)
- [Maze generation algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Maze_generation_algorithm)
- [Breadth-first search (Wikipedia)](https://en.wikipedia.org/wiki/Breadth-first_search)
- [PEP 8](https://peps.python.org/pep-0008/) and [PEP 257](https://peps.python.org/pep-0257/)

### AI usage

AI coding assistants were used as a learning and productivity aid: for code
walkthroughs and concept explanations, for structuring error handling, and for
editing this documentation. All code and design decisions were reviewed, tested
and understood by the team before being committed.

## License

Released under the [MIT License](LICENSE.md).
