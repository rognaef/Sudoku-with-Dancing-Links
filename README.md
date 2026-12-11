# Sudoku with Dancing Links

A Java Sudoku game whose solver and puzzle generator are built on **Donald Knuth's Dancing Links (DLX)**, an efficient implementation of **Algorithm X** for exact cover problems.

The game itself is a Swing desktop application with three difficulty levels, hints, undo/redo, save/load and a timer. The interesting part is underneath: every puzzle is solved, and every generated puzzle is checked for a unique solution, by DLX.

---

## Why Dancing Links?

A naive backtracking solver tries a digit, recurses, and on failure has to restore the board, often by copying state. Algorithm X does the same kind of search, but on an abstract **exact cover matrix**. Dancing Links makes the two operations that search needs, *removing* a choice and *restoring* it, cost **O(1) per link**, without copying anything.

The key idea: a node removed from a doubly linked list still remembers its neighbours.

```java
// remove x from the list
x.left.right = x.right;
x.right.left = x.left;

// ...later, put it back exactly where it was
x.left.right = x;
x.right.left = x;
```

Because backtracking undoes operations in exactly the reverse order, the links "dance" out and back in, and the matrix is always restored to its previous state for free.

---

## Step 1: Sudoku as an exact cover problem

Exact cover: given a 0/1 matrix, choose a set of rows so that **every column contains exactly one 1**.

| | Count | Meaning |
|---|---|---|
| **Rows** | 9 × 9 × 9 = **729** | one per possible placement "digit *d* in cell (*r*, *c*)" |
| **Columns** | 4 × 81 = **324** | one per constraint that must be satisfied exactly once |

The 324 columns are four blocks of 81 constraints:

1. **Cell:** each cell contains exactly one digit
2. **Row:** each row contains each digit exactly once
3. **Column:** each column contains each digit exactly once
4. **Box:** each 3×3 box contains each digit exactly once

Every placement row therefore has exactly **four 1s**, one in each block. Choosing 81 rows that cover all 324 columns exactly once *is* a valid, complete Sudoku.

The row index of a placement is computed in `ExactCover`:

```java
(row - 1) * GRIDSIZE * GRIDSIZE + (column - 1) * GRIDSIZE + (num - 1)
```

**Givens** are handled before the search starts: for a given digit, all *other* placement rows of that cell are cleared, so Algorithm X has no choice to make there.

---

## Step 2: The Dancing Links structure

The sparse matrix is stored as a grid of **circular doubly linked lists**: every 1 becomes a node linked to its neighbours in all four directions.

```
          header ⇄ C0 ⇄ C1 ⇄ C2 ⇄ … ⇄ C323 ⇄ (back to header)
                   ⇅    ⇅    ⇅           ⇅
row r1:            ●  ⇄  ─  ⇄ ●  ⇄ …  ⇄  ●        (4 nodes per row,
                   ⇅         ⇅           ⇅          circular left/right)
row r2:            ●  ⇄ ●  ⇄ …                    (circular up/down
                   ⇅    ⇅                           within each column)
```

| Class | Role |
|---|---|
| `DancingNode` | A 1 in the matrix. Fields `left`, `right`, `top`, `bottom` and a reference to its `column`. Methods to unlink and relink itself horizontally or vertically. |
| `ColumnNode` | Column header (extends `DancingNode`). Adds `size` (number of 1s still in the column) and a `name`. Implements `cover()` and `uncover()`. |
| `DancingLinks` | Builds the structure from the 729 × 324 matrix: a `header` node, 324 column headers, one node per 1. Converts a found solution back into a 9×9 grid. |
| `ExactCover` | Builds the cover matrix from a Sudoku grid (0 = empty cell). |
| `AlgorithmX` | The recursive search. |
| `Solver` | Public entry point: `solve(int[][])` and `checkOnlyOneSolution(int[][])`. |

### cover / uncover

Choosing a placement means its constraints are now satisfied, so those columns, and every other row that would also satisfy them, must disappear.

`cover()` unlinks the column header from the header list, then walks down the column and unlinks every node of every row in it from *their* columns (updating `size`). `uncover()` does the exact opposite, **in reverse order**: walking up instead of down and left instead of right. That is what guarantees every link is restored correctly.

---

## Step 3: Algorithm X

```
search():
    if header.right == header:          // no columns left
        record solution; return
    c = column with the smallest size   // Knuth's "S heuristic"
    cover(c)
    for each row r in c (top → bottom):
        add r to the partial solution
        for each node j in r (left → right): cover(j.column)
        search()
        for each node j in r (right → left): uncover(j.column)
        remove r from the partial solution
    uncover(c)
```

* **S heuristic:** always branching on the column with the fewest remaining options keeps the search tree very small. For most Sudokus this is a forced move (size 1), so DLX effectively applies "naked/hidden singles" automatically.
* **Early stop:** the search counts solutions and stops after the second one. That is all that is needed to tell *no solution*, *unique* and *multiple solutions* apart.

---

## Puzzle generation

The generator uses the solver twice:

1. **Random solved grid:** place a few random, rule-conforming digits, then let DLX complete the grid.
2. **Remove digits:** remove cells in random order. After each removal, `Solver.checkOnlyOneSolution` verifies the puzzle is still **unique**; if not, the digit goes back.

Clues left per difficulty:

| Difficulty | Clues |
|---|---|
| Easy | 38–42 |
| Medium | 32–36 |
| Hard | 26–30 |

---

## Project structure

```
Programm/Sudoku/src/
├── start/                      # main entry point (start.Sudoku)
├── model/
│   ├── sudokuSolver/
│   │   ├── Solver.java
│   │   └── solverFunction/     # ExactCover, DancingLinks, DancingNode,
│   │                           # ColumnNode, AlgorithmX
│   ├── sudokuGenerator/        # Generator + random grid / digit removal
│   ├── temporaryFileSystem/    # undo / redo (memento)
│   └── xmlHandling/            # save / load games
├── view/                       # Swing GUI
├── control/                    # listeners (MVC controller)
└── jUnitTest/                  # solver, generator and timeout tests
Dokumente/                      # project documentation, UML, test docs (German)
Sudoku.jar                      # prebuilt application
```

---

## Running

**Prebuilt:**

```bash
java -jar Sudoku.jar
```

**From source** (Java 15+): the project ships an Eclipse-generated Ant file, `Programm/Sudoku/build.xml`.

```bash
cd Programm/Sudoku
ant build      # compile
ant Sudoku     # start the GUI
ant jUnitTest  # run the tests
```

> The JUnit jar paths in `build.xml` are absolute paths from the original development machine. Adjust them to your local JUnit 4/5 installation before running the tests.

---

## Tests

JUnit tests cover the solver against known solutions, the uniqueness check, and performance: `SolverTimeoutTest` solves puzzles **100 times within 200–300 ms**, including the empty grid.

---

## References

* Donald E. Knuth, *Dancing Links*, 2000. [arXiv:cs/0011047](https://arxiv.org/abs/cs/0011047)
* [Exact cover: Sudoku](https://en.wikipedia.org/wiki/Exact_cover#Sudoku) (Wikipedia)
