# Rubik's Cube Solver 🧩

An optimized, high-performance Rubik's Cube solver built entirely in C++. This project models the complex permutations of a Rubik's Cube and calculates the most efficient sequence of moves to reach the solved state.

## 🚀 Core Algorithms & Mathematics
To handle the massive state-space of a Rubik's Cube (over 43 quintillion possible configurations), this solver relies on advanced graph algorithms and mathematical modeling:

* **Iterative Deepening A* (IDA*):** Implemented the $IDA^*$ search algorithm with optimized heuristics to traverse the state-space tree without excessive memory overhead.
* **Group Theory Logic:** Modeled the cube's permutations using group theory principles, allowing for $O(1)$ state transitions during manipulations.
* **Performance:** Optimized memory allocation and search depth to derive near-optimal solutions for complex scrambled states in sub-milliseconds.

## 💻 Tech Stack
* **Language:** C++
* **Core Concepts:** Data Structures, Graph Theory, Pathfinding Algorithms, Object-Oriented Programming (OOP)

## ⚙️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/mahendragothwal/rubiks-cube-solver.git](https://github.com/mahendragothwal/rubiks-cube-solver.git)