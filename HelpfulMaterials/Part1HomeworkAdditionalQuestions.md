# Part 1: Oral Exam Example Questions

## Seminar 01: Uninformed Search

**Main points:** problem formulation (state, successor function, goal test, path cost), BFS / DFS / UCS / DLS / IDS, completeness and optimality, memory, repeated states.

### Task: Frog Leap puzzle

The board has **2N + 1** cells. The N frogs on the left look right (`>`), the N frogs on the right look left (`<`), and the middle cell is empty (`_`). A frog can only move in the direction it is looking. It can either move into the empty cell right in front of it, or jump over one frog into the empty cell behind that frog. The goal is to swap the two groups of frogs.

For N = 2 the start is `>>_<<` and the goal is `<<_>>`.

### Question 1.1
How would you formulate this as a search problem? Define the state, the initial state, the goal test, the successor function and the path cost. What are **b**, **d** and **m**?

<details>
<summary><b>Key points of a good answer</b></summary>

- **State:** the board as a string or array of length 2N + 1. It helps to also keep the index of the empty cell, so you don't have to search for it.
- **Initial state:** `>…>_<…<`. **Goal test:** the board equals `<…<_>…>`.
- **Successor function:** only a frog at most 2 cells away from the empty cell can move: a `>` at empty − 1 or empty − 2, or a `<` at empty + 1 or empty + 2. So there are at most 4 moves: **b ≤ 4**.
- **Path cost:** the number of moves.
- Every solution has exactly **N² + 2N** moves (8 for N = 2): N² jumps, because each `>` must jump past each `<` once, and 2N single steps. No state in the tree is deeper than that, so **d = m = N² + 2N**.
</details>

### Question 1.2
Can the search ever return to a state it has already visited? Do you need a visited set? What happens in a state where no frog can move?

<details>
<summary><b>Key points of a good answer</b></summary>

- **No.** Every move takes one frog forward, and frogs never move back, so there are **no cycles**. The search tree is finite.
- So DFS always terminates, even without a visited set. In problems where moves can be undone, DFS without a visited set can loop forever.
- A visited set can still save some work, because the same state can be reached by different move orders. For N = 2 the tree has 33 nodes but only 23 different states.
- **Dead ends:** many states are not the goal and have no legal move, for example `>><<_`. DFS reaches such a state, cannot continue, and **backtracks** to try another move. That is why the notebook's `dfs_frogs` swaps the frogs back after a failed move.
</details>

### Question 1.3
In the notebook, DFS solves N = 15 much faster than BFS. Why? DFS is not optimal in general, so why is that not a problem here? Would IDS help?

<details>
<summary><b>Key points of a good answer</b></summary>

- **The goal is at the deepest level** (d = m). BFS gains nothing from going level by level: it has to expand every node above the last level before it reaches the goal. DFS can find the goal after exploring only part of the tree.
- **The tree is symmetric:** there are only two solutions, mirror images of each other. DFS finds one in the first half of the tree, while BFS explores both halves.
- **Memory and copying:** BFS stores the whole frontier and copies the board for every state in the queue. DFS keeps a single board, changes it in place and undoes the move when it backtracks. Its memory is O(b·m), compared with O(b^d) for BFS.
- **Optimality:** every solution has the same number of moves, so any solution DFS finds is optimal.
- **IDS does not help.** It would repeat all the upper levels for every limit up to d = m, which is pure overhead because the solution is at the bottom anyway. IDS pays off when the solution is shallow compared with the depth of the tree.
</details>

---

## Seminar 02: Informed Search

**Main points:** heuristics, admissibility and consistency, dominance, relaxed problems, Greedy vs A*, hill climbing and local optima, beam search, IDA*.

### Task: Sliding blocks (N-Puzzle)

The board is a square with tiles numbered 1 to N and one empty cell (0). A move slides a tile next to the empty cell (above, below, left or right of it) into the empty cell. The goal is to put the tiles in order, with the empty cell in a given position (bottom-right by default). The program must print the **length of the optimal solution** and the moves, using **IDA\*** with the **Manhattan distance**.

Example for N = 8, solved in 2 moves (`left`, `left`):

```
1 2 3        1 2 3
4 5 6   →    4 5 6
0 7 8        7 8 0
```

### Question 2.1
How would you formulate this as a search problem? Propose two heuristics. Why are they admissible?

<details>
<summary><b>Key points of a good answer</b></summary>

- **State:** the arrangement of the tiles, plus the position of 0. **Actions:** up to 4 moves (b ≤ 4), depending on where the empty cell is. **Path cost:** 1 per move. **Goal test:** the target arrangement.
- **h1, Hamming distance:** the number of tiles that are not in their place.
- **h2, Manhattan distance:** the sum over all tiles of |row − goal row| + |col − goal col|.
- Both come from **relaxed problems**. Hamming is the exact cost if a tile could jump anywhere in one move. Manhattan is the exact cost if a tile could slide to a neighboring cell even when it is occupied. A real move shifts one tile by one cell, so it can lower Manhattan by at most 1. Neither heuristic **overestimates**.
</details>

### Question 2.2
Which heuristic is better, Hamming or Manhattan, and why? What would you lose by using **greedy best-first search** instead of A\* or IDA\*?

<details>
<summary><b>Key points of a good answer</b></summary>

- Manhattan ≥ Hamming for every board, because each misplaced tile is at least 1 cell away. Both are admissible, so **Manhattan dominates Hamming** and expands fewer nodes. Numbers from the lecture for the 8-puzzle with d = 24: IDS expands about 54 billion nodes, A\* with Hamming 39,135 and A\* with Manhattan 1,641.
- With h = 0, A\* becomes UCS (here the same as BFS, since all moves cost 1).
- **Greedy** uses f = h and ignores the cost already paid (g). It usually finds *a* solution quickly, but not the shortest one, and the program must print the **optimal** length.
</details>

### Question 2.3
Why use **IDA\*** rather than A\* here? How does IDA\* work, and what does it cost?

<details>
<summary><b>Key points of a good answer</b></summary>

- A\* keeps every generated node in memory, which is O(b^d). It runs out of memory on the 15- and 24-puzzles; the 15-puzzle alone has about 10^13 reachable boards.
- **IDA\***: a DFS with a limit on **f = g + h**. Start with threshold = h(start) and cut off every node with f > threshold. If the goal is not found, the next threshold is the **smallest f that exceeded** the old one. Memory is **O(b·d)**, and IDA\* is still optimal with an admissible h.
- **Cost:** it re-expands nodes in every iteration and has no visited set, so it can revisit boards.
- Cheap optimizations:
  - never undo the previous move (left right left right …);
  - update the Manhattan distance incrementally, since only one tile moves and h changes by ±1.
</details>

### Question 2.4
The input board is **unsolvable**. What does IDA\* do? What does A\* do? What should your program do first?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Half of all boards cannot reach the goal.** A move never changes a certain parity: the number of inversions, combined with the row of the empty cell on boards of even width.
- **IDA\*** never finds the goal. Each iteration ends without success, and the threshold grows forever, so the program **never terminates**.
- **A\*** with a visited set stops only after it has visited every reachable board: 181,440 for the 8-puzzle, which is fine, but about 10^13 for the 15-puzzle, so it runs out of memory first.
- **Check solvability first** (count the inversions) and print −1 immediately. A search algorithm can prove "no solution" only by exhausting the whole reachable space.
</details>

---

## Seminar 03: Constraint Satisfaction Problems

**Main points:** variables, domains and constraints, types of constraints, constraint graph, backtracking, forward checking / arc consistency, MRV and LCV, min-conflicts, random restart.

### Task: N-Queens

Place **N queens** on an **N × N** chessboard so that no two queens attack each other: no two queens may share a row, a column or a diagonal. The program must work for **N = 10,000**, using the **min-conflicts** algorithm.

### Question 3.1
How would you define the **variables, domains and constraints** in this problem? How does your choice of variables change the size of the search space?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Naive:** each queen can be on any of the N² cells. For N = 4 there are C(16, 4) = 1,820 placements.
- **Better:** one variable per column. **Q_i** is the row of the queen in column i, and its **domain** is {0, …, N − 1}. The column constraint then holds by construction, which leaves 4^4 = 256 boards for N = 4. With exactly one queen per row as well (a permutation), there are only 4! = 24.
- **Constraints** for every pair i ≠ j: Q_i ≠ Q_j (rows) and |Q_i − Q_j| ≠ |i − j| (diagonals). These are **binary** constraints. Every pair of queens is constrained, so the constraint graph is **complete**.
- **Main idea:** a good representation removes constraints by construction and shrinks the search space.
</details>

### Question 3.2
What **algorithms** can you use to solve the problem? Briefly explain how they work. Why use min-conflicts instead of backtracking? What does your program do for **N = 3**?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Backtracking:** place the queens column by column. In each column, try the rows that don't conflict with the queens already placed. If no row works, go back to the previous column. Forward checking and MRV help. It is **complete**, but exponential, so it cannot handle N = 10,000.
- **Min-conflicts** (local search):
  1. Start from a full board (random, or one queen per row).
  2. Pick a queen that has conflicts and move it, within its column, to the row with the **fewest conflicts**. Break ties randomly.
  3. Repeat until no conflicts are left.
- Min-conflicts works because solutions are **everywhere** in the search space: a small number of repairs is enough, even for very large N.
- **N = 2 and N = 3 have no solution.** Backtracking explores every possibility and reports "no solution". Min-conflicts never reaches 0 conflicts, so it **loops forever** unless you add an iteration limit. Local search is **incomplete**: it cannot prove that no solution exists.
</details>

### Question 3.3
Your first version has two problems:

1. For N = 4 it sometimes moves the same queens back and forth forever.
2. For N = 10,000 even a single step is too slow.

Why does each one happen, and how do you fix it?

<details>
<summary><b>Key points of a good answer</b></summary>

- **1. Loops:** deterministic choices, such as always taking the first queen with the most conflicts and always taking the first row with the fewest, can create a cycle or get stuck in a local minimum. **Fix:** break ties **randomly**, and **restart** after k·N steps without a solution.
- **2. Speed:** counting a queen's conflicts by checking every other queen costs O(N) per row, so O(N²) per step. **Fix:** keep counters of the queens in each **row**, each **positive diagonal** (index row + col) and each **negative diagonal** (index N − 1 − row + col); there are 2N − 1 diagonals of each kind. Then:
  - the conflicts of any cell take O(1) to compute;
  - finding the best row for a queen takes O(N);
  - moving a queen updates just a few counters.
- A better starting board (one queen per row, or a greedy placement) also starts with fewer conflicts.
</details>

---

## Seminar 04: Genetic Algorithms

**Main points:** gene, chromosome and population, fitness function, selection methods and selection pressure, crossover (and keeping solutions valid), mutation, elitism, premature convergence, GA as a local search.

### Task: Travelling Salesman Problem (TSP)

You are given **N cities** (N ≤ 100) with coordinates. Find the **shortest route that visits every city exactly once**. The starting city does not matter, and the route does not return to the start. Solve it with a **genetic algorithm** and print the best route length over the generations.

(The other GA homework option, Knapsack, is covered in Question 4.4.)

### Question 4.1
How would you represent a solution? What are the **gene**, the **chromosome** and the **population** here? What **fitness function** would you use? How big is the search space?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Gene:** a city. **Chromosome:** a permutation of the N cities, which is the order in which they are visited. **Population:** many routes, for example a few hundred random permutations.
- **Fitness:** the route length, i.e. the sum of the distances between consecutive cities (with no edge back to the start). We want to minimize it, so either use 1 / length, or use tournament or rank selection directly on the length.
- **Search space:** N! orders, or N!/2 because a route and its reverse have the same length. For N = 100 that is about 10^158, so trying every route is impossible.
</details>

### Question 4.2
You apply ordinary **one-point crossover** to two routes. What goes wrong? Which crossover and which mutation would you use for TSP, and why?

<details>
<summary><b>Key points of a good answer</b></summary>

- The child takes the first part of parent 1 and the second part of parent 2. Some cities then appear **twice** and others are **missing**, so it is not a valid route.
- **Crossovers that keep a valid permutation:**
  - one-point crossover **without duplicates:** keep parent 1's first part, then add the missing cities in the order they appear in parent 2;
  - **PMX:** exchange a segment and fix the duplicates using the mapping between the two segments;
  - **CX:** each position takes its city from the parent assigned to its cycle.
- **Mutation:** swap, insert and reverse all keep a valid permutation. **Reverse** fits TSP best. The length depends on which cities are neighbors (the edges), not on their positions. Reversing a segment changes only the 2 edges at its ends, and the inside is traveled backwards at the same length. A swap can change up to 4 edges.
</details>

### Question 4.3
What is the role of **crossover** and of **mutation**? What happens if the mutation rate is **0**, or **very high**? You print the best route of each generation, and sometimes it is **longer** than in the previous generation. Why, and how do you prevent it?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Crossover** combines good parts (sub-routes) of two parents. **Mutation** brings in new orders and keeps the population diverse.
- **Rate 0:** the GA only recombines what already exists. The population becomes uniform and gets stuck in a local optimum.
- **Very high rate:** good sub-routes are destroyed every generation, and the GA turns into a random search.
- **The best length gets worse** when the best route is not selected, or is changed by crossover or mutation. **Fix: elitism.** Copy the best route (or a few of the best) unchanged into the next generation. Then the best length can never get worse.
</details>

### Question 4.4
The other homework option is the **Knapsack problem**: choose a subset of items with the maximum total value without exceeding the capacity. What changes in your GA?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Encoding:** a binary string of length n, where gene i = 1 means item i is taken. The search space is 2^n.
- **Fitness:** the total value of the chosen items.
- Ordinary one-point, two-point or uniform crossover and bit-flip mutation work fine here. There is no duplicates problem, because every bit string is a valid subset.
- **The new problem is overweight children.** Options:
  - **penalty:** fitness 0, or the value minus a penalty proportional to the extra weight;
  - **repair:** remove items, for example those with the worst value-to-weight ratio, until the load fits.
- **Main idea:** the GA loop stays the same. The encoding, the operators and the handling of constraints depend on the problem.
</details>

---

## Seminar 05: Games (Adversarial Search)

**Main points:** types of games (perfect/complete information, deterministic/chance), Minimax and when it is optimal, alpha-beta pruning and move ordering, cutoff search and evaluation functions, iterative deepening, utility design.

### Task: Tic-Tac-Toe

Two players, X and O, take turns placing their mark in an empty cell of a **3 × 3** board. The first player to get **three marks in a row** (horizontally, vertically or diagonally) wins. If the board fills up, the game is a draw. You want to write an AI that plays against a human, and either side can move first.

### Question 5.1
How would you represent this game for **Minimax**? Define the state, the moves, the terminal test and the utility. What **type of game** is this, and why does that matter? Can Minimax search the **whole** game tree?

<details>
<summary><b>Key points of a good answer</b></summary>

- **State:** the board plus whose turn it is. **Moves:** place your mark in any empty cell. **Terminal test:** three in a row, or a full board.
- **Utility** (from the AI's point of view): +1 for a win, 0 for a draw, −1 for a loss. The AI is **MAX** and the human is **MIN**, whether the AI plays X or O.
- **Type of game:** two-player, turn-based, deterministic and zero-sum, with perfect (and complete) information. Minimax relies on exactly these properties. Its value is the best result the AI can **guarantee against an optimal opponent**.
- **Full search:** yes. There are at most 9! = 362,880 move sequences, so the AI can search to the end of the game with **no depth limit and no evaluation function**.
- **If a die roll were added:** you would need chance nodes, whose value is the expected value of their children (**Expectimax**).
</details>

### Question 5.2
You add **alpha-beta pruning** to your Minimax player. Can the AI now end up with a worse result? When can it skip a branch? What makes it skip more?

<details>
<summary><b>Key points of a good answer</b></summary>

- **No.** Alpha-beta returns the same value as Minimax. It only skips branches that cannot change the decision, so the result is the same and only the amount of work changes.
- **α** is the best value MAX can already guarantee, and **β** is the best value MIN can already guarantee. When **α ≥ β**, the rest of the node's children can be skipped.
- **Example:** the AI already has a move that guarantees a draw (α = 0). In another move, the first human reply it checks makes the human win (−1). That move is worth at most −1, which is worse than the draw, so the AI skips the human's other replies.
- **Move ordering** decides how much gets pruned. Try promising moves first: winning moves, blocking moves, then the center and the corners. With perfect ordering the time drops from O(b^m) to O(b^(m/2)).
</details>

### Question 5.3
The AI uses the utility +1 / 0 / −1. A tester reports a "bug": the human makes a mistake, the AI **has a winning move right now**, but it plays a different move and wins only two moves later. Is this a bug? How would you fix it? Can this AI ever **lose**?

<details>
<summary><b>Key points of a good answer</b></summary>

- **It is not a bug in Minimax.** Every winning move has the same value (+1), so the AI picks whichever winning move it finds first, fast or slow.
- **Fix:** include the depth in the utility: **10 − depth** if the AI wins, **depth − 10** if it loses and 0 for a draw. The AI then prefers the **fastest win** and, when it is losing, the **slowest loss**.
- **It never loses.** Tic-Tac-Toe is a draw with perfect play, so the AI either draws or wins when the human makes a mistake. Minimax guarantees the best outcome against an optimal opponent. It does not set traps for a weak one.
</details>

### Question 5.4
You extend the game to a **15 × 15 board** where you need **five in a row**. What stops working, and what would you change?

<details>
<summary><b>Key points of a good answer</b></summary>

- **Searching to the end of the game is no longer possible.** The board has 225 cells, so b ≈ 225 and m ≤ 225, and even alpha-beta cannot reach the terminal states.
- **Cutoff search:** stop at a depth limit and score the position with an **evaluation function** instead of the real result. For example, use a weighted sum of (my open lines of 2, 3 and 4) minus (the opponent's). Real wins and losses still get ±large.
- **Iterative deepening** under a time limit: search depth 1, 2, 3, … and play the best move from the last completed depth. The previous depth also gives a good move order for alpha-beta.
- Reduce b by considering only the empty cells near existing marks.
- The AI is now only as good as its evaluation function and its search depth.
</details>
