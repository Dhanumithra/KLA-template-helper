# KLA SDE Intern Hackathon & Interview Helper

A curated collection of algorithm playbooks, C++17 & Python 3 code templates, data-parsing guides, and semiconductor physics references built for fast problem identification and clean implementation during the **KLA SDE Intern Hiring Hackathon** and technical interviews.

---

## Quick Navigation: Which PDF Should I Open?

| If the problem involves... | Open this PDF |
| :--- | :--- |
| **Graphs, trees, shortest paths, MST, or DAG DP** | `Graph_Algorithms_Mastery.pdf` |
| **General DSA patterns, DP, greedy, or trade-offs** | `DAA Complete Hackathon & Interview Playbook...pdf` |
| **Step-by-step LeetCode thought-process walkthroughs** | `KLA Hackathon & Interview Prep — Curated LeetCode...pdf` |
| **2D grids, defect clusters, coordinates, or LRU cache** | `KLA_Geometry_Matrix_Cache_Playbook_Corrected.pdf` |
| **Reading/writing CSV, JSON, logs, or NumPy arrays** | `File I_O & Data Parsing Reference Guide...pdf` |
| **Converting C++ STL logic to Python, NumPy, or Pandas** | `Cpp17_to_Python3_DataScience_Reference.pdf` |
| **Optics, wafer stress, yield models, or metrology math** | `KLA_Physics_Metrology_Formula_Sheet.pdf` |
| **Git commands, branching, or resolving push/merge errors** | `Git_GitHub_Reference_Sheet.pdf` |

---

## Repository Contents

### Core Algorithms & Interview Prep
* **`DAA Complete Hackathon & Interview Playbook (Python & C++).pdf`**
  Comprehensive Design & Analysis of Algorithms handbook covering 40 core algorithms across 9 modules, complete with C++17 and Python 3 implementations, complexity matrices, and paradigm trade-offs.
* **`KLA Hackathon & Interview Prep — Curated LeetCode Problem Bank.pdf`**
  Curated set of 71 high-frequency LeetCode problems across 10 modules featuring six-part interview walkthroughs, a thinking-aloud framework, and pattern recognition cheat sheets.
* **`Graph_Algorithms_Mastery.pdf`**
  Visual guide covering BFS, DFS, Dijkstra's algorithm, Kruskal's MST (with Disjoint Set Union), and Topological DAG DP. Includes a 10-second problem-identification matrix, graph diagrams, C++17/Python 3 templates, and a 4-sentence interview explanation script.

### Domain-Specific & Data Engineering Templates
* **`KLA_Geometry_Matrix_Cache_Playbook_Corrected.pdf`** *(and `Computational Geometry, 2D Matrix & Cache_...pdf`)*
  High-yield C++17 and Python 3 templates tailored for spatial and grid problems: `CCW` orientation, segment intersection, point-in-polygon, Convex Hull, spatial grid hashing, 8-directional 2D defect clustering, $O(1)$ 2D prefix sums (integral images), sliding-window convolution, $O(1)$ LRU Cache, and interval merging.
* **`File I_O & Data Parsing Reference Guide (C++ & Python).pdf`**
  Ready-to-paste templates for stream redirection (`freopen`, `fstream`, `sys.stdin`/`sys.stdout`), CSV/TSV and JSON/JSONL parsing in C++17 and Python 3, and NumPy array loading (`np.loadtxt`, `np.genfromtxt`, `.npy` binary caching).
* **`Cpp17_to_Python3_DataScience_Reference.pdf`**
  Side-by-side C++17 STL to Python 3 migration guide covering data structures (`vector`, `unordered_map`, `priority_queue`, `lower_bound` equivalents), built-in functions, memory-aliasing traps, vectorized NumPy operations, and Pandas DataFrame workflows.

### Domain Physics & Developer Workflow
* **`KLA_Physics_Metrology_Formula_Sheet.pdf`**
  Applied semiconductor physics and metrology reference covering optical resolution/diffraction, thin-film interference, Rayleigh scattering, electron-beam physics, Stoney wafer-curvature stress, semiconductor yield models, and computational image-processing equations—each paired with physical intuition and KLA tool context.
* **`Git_GitHub_Reference_Sheet.pdf`**
  Command-line cheat sheet for Git architecture, daily staging/committing, branching, stashing, time-travel recovery (`restore`, `reset`, `revert`, `reflog`), and step-by-step fixes for common Git errors.