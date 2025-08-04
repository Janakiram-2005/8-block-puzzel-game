8-Puzzle Solver
This is an interactive, web-based application that finds the solution to a classic 8-puzzle game. You can define both the initial and goal configurations of the puzzle, and then use either the Breadth-First Search (BFS) or Depth-First Search (DFS) algorithm to find and visualize the solution path.

Features
Interactive Puzzle Board: A visual 3x3 grid that displays the puzzle's current state and animates the solution step-by-step.

Customizable States: You can specify both the initial and goal states of the puzzle using a simple 9-digit string (e.g., "182043765").

Algorithm Selection: Choose between two classic search algorithms:

Breadth-First Search (BFS): Guaranteed to find the shortest possible solution path.

Depth-First Search (DFS): Finds a solution path, but not necessarily the shortest one.

Solvability Check: The application automatically checks if a given puzzle configuration is solvable before attempting to find a solution.

Easy Controls: Includes buttons to load sample puzzles, preview configurations on the board, and run the solver.

How to Use
Set the Initial State:

In the Initial State text box, type a 9-digit string representing your starting puzzle. Use the numbers 0 through 8, with 0 representing the empty space.

Click the "Update Board" button to see your configuration on the puzzle board.

Alternatively, click "Load Sample" to use a pre-defined solvable puzzle.

Set the Goal State:

In the Goal State text box, enter the 9-digit string for your desired final configuration.

Click the "Preview Goal" button to visualize the target state on the board.

Alternatively, click "Load Default" to use the standard goal state (123456780).

Choose an Algorithm:

Use the dropdown menu to select either BFS or DFS.

Solve the Puzzle:

Click the "Solve" button.

The application will display the solution by animating the tiles on the board. The status message will show the total number of moves required.

Technical Details
The application is built entirely with HTML, CSS (Tailwind CSS), and JavaScript. The core logic for finding a solution is implemented using two fundamental graph traversal algorithms:

Breadth-First Search (BFS): This algorithm explores all neighbor nodes at the present depth prior to moving on to the nodes at the next depth level. It uses a queue data structure and is ideal for finding the shortest path from a start to a goal state.

Depth-First Search (DFS): This algorithm explores as far as possible along each branch before backtracking. It uses a stack data structure. While it can be faster to find a solution, it does not guarantee the solution will be the most optimal one.

Files Included
index.html: A single, self-contained file with all the HTML structure, CSS styling, and JavaScript logic needed to run the application.
