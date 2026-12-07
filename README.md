# A* and Best-First Search on a Height Map

Two informed search algorithms in plain Java that find a route across a **grid of terrain heights**, where climbing
costs more than walking on the flat. A* orders the frontier by `g + h` (cost so far plus estimate), Best-First Search
by `h` alone, and three interchangeable heuristics let you compare how each choice changes the path, its cost and the
number of iterations.

University project for Artificial Intelligence, Universitat Rovira i Virgili (2025).

## Features

- Loads a map from a text file: each number is the height of a cell, `X` is a cell you can't enter.
- **A\*** (`algorithms.AStar`) and **Best-First Search** (`algorithms.BestFirstSearch`), both with a
  `PriorityQueue` frontier and 4-way movement (up, down, left, right).
- Three heuristics behind one `Heuristic` interface (`heuristics.HeuristicImplementation`):
  1. Manhattan distance plus the height difference to the goal.
  2. Height difference to the goal only.
  3. "Movement time": Manhattan distance plus the climb still needed (at least 1).
- Prints the path as a list of coordinates, then the grid with the path marked `*` and blocked cells as `X`, the
  total cost and the number of iterations.
- Two sample 10×10 maps in `src/data/`.

## How it works

```
matrix.txt ─► MapGrid (int[][], X = -1) ─► search from (0,0) to (9,9) ─► reconstructPath() ─► grid with * + cost
                                              │
                         PriorityQueue<Node>, ordered by Node.compareTo():
                            A*          f = g + h
                            Best-First  h
```

1. `MapGrid` reads the file line by line and stores the heights in an `int[][]`, with `X` stored as `-1`.
2. The start node goes into a priority queue. Each iteration takes the best node, stops if it is the goal, marks it
   visited and pushes its four neighbours.
3. A move costs 1 on flat ground or downhill, and `1 + climb` uphill.
4. When the goal is reached, the path is rebuilt by following each node's `parent` back to the start.

## Design decisions and what I learned

- **One `Node` class for both algorithms.** `Node` implements `Comparable`, and a static flag
  (`Node.setUseAStar(true/false)`) switches the ordering between `g + h` and `h`. That is the whole difference
  between A* and greedy Best-First Search, which the code makes easy to see. A static flag is also global state:
  both algorithms can't run in the same program with different orderings at the same time.
- **Heuristics behind an interface.** The search code doesn't know which heuristic it uses; it receives a number
  (1, 2 or 3) and the `Heuristic` implementation does the rest, so a new heuristic is one new method.
- **Admissibility.** Downhill moves cost the same as flat ones, so heuristics 1 and 2, which use the *absolute*
  height difference, can overestimate when the goal is lower than the current cell, and A* then loses its guarantee
  of the cheapest path. Heuristic 3 never returns less than 1, so it overestimates by 1 at the goal. The Manhattan
  distance plus only the climb still needed, `max(0, goalHeight - height)`, would never overestimate.
- **Known issues.** `BestFirstSearch.isValid()` checks the grid bounds and visited cells but not `X` cells, so
  Best-First Search can route through a blocked cell. The search charges 1 for a downhill step, while
  `reconstructPath()` reports 0.5 for it, so the printed total cost doesn't match the cost the search minimised.

## Run it locally

There is no build tool; the project was opened in IntelliJ IDEA and VS Code (`IA-Prac-1.iml`, `.vscode/`). With a
JDK installed, from the repository root:

```bash
javac -d bin $(find src -name "*.java")
java -cp bin main.Main
```

Run it from the repository root, because `Main` opens the map by the relative path `src/data/matrix2.txt`.
`Main` currently runs Best-First Search with heuristic 3 on `matrix2.txt`; the A* run on `matrix.txt` is the
commented-out block above it. To change algorithm, heuristic, map, start or goal, edit `Main.java`.

## Project structure

```
src/
  main/Main.java                         entry point: picks map, algorithm, heuristic, start and goal
  algorithms/AStar.java                  A* search
  algorithms/BestFirstSearch.java        greedy Best-First Search
  heuristics/HeuristicImplementation.java  the three heuristics
  services/Heuristic.java                heuristic interface
  models/Node.java                       position, g, h, parent; ordering for the priority queue
  utils/MapGrid.java                     map loading, path reconstruction and printing
  data/matrix.txt, matrix2.txt           sample 10×10 height maps
```
