# Sokoban via SAT

A small Python notebook that encodes a one-box Sokoban puzzle as a propositional satisfiability problem.

The variables describe the player and box positions at each time step. CNF clauses encode the initial board, walls, movement and pushing constraints, and the goal. The solver tries successive step bounds and decodes a satisfying assignment into a sequence of boards.

![Sokoban board animation](Sokoban_ani.gif)

## Run

Open [Main.ipynb](Main.ipynb) in Jupyter or Colab and run the cells. The notebook installs `python-sat` and contains an example. Change the board, goal, and step limit in its final cell:

```python
goal_position = (3, 3)
StartBoard = [
    [0, 0, 0, 0, 0],
    [0, 'p', 0, 0, 0],
    [1, 1, 1, 0, 0],
    [0, 0, 0, 'b', 0],
    [0, 0, 0, 0, 0],
]
max_steps = 11
solve_sokoban(StartBoard, goal_position, max_steps)
```

Board symbols: `0` is empty, `1` is a wall, `p` is the player, and `b` is the box. Coordinates are zero-based (row, column).

This is an experimental, bounded solver for single-box examples, not a general-purpose Sokoban engine.
