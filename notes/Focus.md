Current Focus
---

###### 2026-10-31

| Task                                                  | Effort | Priority | Notes                  | Block |
|-------------------------------------------------------|-----|-----|--------------------------------|---|
| Rectangular 2D $k=2$ zig-zag numberlink (R2K2-ZZN)    | `7` | `f` | paper? | |
| Elementary Cellular Automata Classification           | `f` | `a` | 70/88 classified, 54 thought to be TME but unknonwn, no plan for 30 |
| cloister and liminal interface method (POMS)          | `c` | `8` | simple first, get some artifacts | Composotile |
| Template optimizations (POMS)                         | `b` | `5` | Can't do larger models without it | Composotile |
| Compositile                                           | `7` | `6` | Can't do larger models without it | |
| West Hubbard                                          | `a` | `4` | blocking on understanding external rays | |
| birb                                                  | `a` | `3` | flocking with angular momentum | |

###### 2026-10-31

| Task                                                  | Effort | Priority | Notes                  | Block |
|-------------------------------------------------------|-----|-----|--------------------------------|---|
| Rectangular 2D $k=2$ zig-zag numberlink (R2K2-ZZN)    | `7` | `f` | solved, optimization for Palomar registry, paper edit, paper submission | |
| Elementary Cellular Automata Classification           | `f` | `a` | 70/88 classified, 54 thought to be TME but unknonwn, no plan for 30 |
| st-Gilbert                                            | `3` | `7` | mostly done, needs special case handling for forced diagonal move | |
| 3D Relative Neighborhood Graph, Convex Hull Heuristic | `7` | `a` | Lean verification, reference implementation, write paper, submit (?) | |
| cloister and liminal interface method (POMS)          | `c` | `8` | simple first, get some artifacts | Composotile |
| Solid grid graph s-t HP                               | `6` | `9` | completed, paper editing, publishing | |
| Template optimizations (POMS)                         | `b` | `5` | Can't do larger models without it | Composotile |
| Compositile                                           | `7` | `6` | Can't do larger models without it | |
| West Hubbard                                          | `a` | `4` | blocking on understanding external rays | |
| birb                                                  | `a` | `3` | flocking with angular momentum | |

###### 2026-10-11

| Task                                                  | Effort | Priority | Notes                  | Block |
|-------------------------------------------------------|-----|-----|--------------------------------|---|
| Rectangular 2D $k=2$ zig-zag numberlink (R2K2-ZZN)    | `1` | `e` | solved, paper needs publishing | |
| st-Gilbert                                            | `3` | `a` | mostly done, needs special case handling for forced diagonal move | |
| 3D Relative Neighborhood Graph, Convex Hull Heuristic | `a` | `a` | a.s. $O(n)$ relative neighborhood graph for random 3D points, formal verification (?) | |
| MIRPRP Writeup                                        | `7` | `3` | With agentic coding, priorities have changed | |
| cloister and liminal interface method (POMS)          | `c` | `8` | simple first, get some artifacts | Composotile |
| Solid grid graph s-t HP                               | `2` | `f` | completed, paper editing, publishing | |
| Template optimizations (POMS)                         | `b` | `5` | Can't do larger models without it | Composotile |
| Compositile                                           | `7` | `6` | Can't do larger models without it | |
| West Hubbard                                          | `a` | `4` | blocking on understanding external rays | |
| birb                                                  | `a` | `3` | flocking with angular momentum | |

###### 2026-03-22

| Task | Effort | Priority | Notes | Block |
|---|---|---|---|---|
| Rectangular 2D $k=2$ zig-zag numberlink (R2K2-ZZN) | `d` | `b` | More general problem needed for st-Gilbert  | |
| st-Gilbert | `9` | `a` | blocking on some type of R2K2-ZZN result | R2KK2-ZZN |
| 3D Relative Neighborhood Graph, Convex Hull Heuristic | `a` | `a` | a.s. $O(n)$ relative neighborhood graph for random 3D points | |
| MIRPRP Writeup | `b` | `9` | wait too long and we'll lose context | |
| cloister and liminal interface method (POMS) | `c` | `8` | simple first, get some artifacts | Composotile |
| Merrell Communication | `9` | `7` | | |
| SGG HC and SGG s-t HP | `f` | `6` | Subsumed in this is SGG:HC writeup, RSGG:HP writeup and communication | |
| Template optimizations (POMS) | `b` | `5` | Can't do larger models without it | Composotile |
| Compositile | `7` | `6` | Can't do larger models without it | |
| West Hubbard | `a` | `3` | blocking on understanding external rays | |


###### 2026-01-02

| Task | Effort | Priority | Notes | Block |
|---|---|---|---|---|
| Gilbert paper | `9` | `f` | Vanilla algorithm only, try for bridges conference. In progress: Feb 1st submission deadline. Initial draft done. | |
| Rectangular 2D $k=2$ zig-zag numberlink (R2K2-ZZN) | `d` | `b` | More general problem needed for st-Gilbert  | |
| st-Gilbert | `9` | `a` | blocking on some type of R2K2-ZZN result | R2KK2-ZZN |
| SWIFRNG | `a` | `a` | a.s. $O(n)$ relative neighborhood graph for random 3D points | |
| MIRPRP Writeup | `b` | `9` | wait too long and we'll lose context | |
| cloister and liminal interface method (POMS) | `c` | `8` | simple first, get some artifacts | Composotile |
| Merrell Communication | `9` | `7` | | |
| SGG HC and SGG s-t HP | `f` | `6` | Subsumed in this is SGG:HC writeup, RSGG:HP writeup and communication | |
| Template optimizations (POMS) | `b` | `5` | Can't do larger models without it | Composotile |
| Compositile | `7` | `6` | Can't do larger models without it | |
| West Hubbard | `a` | `3` | blocking on understanding external rays | |


###### 2025-07-01

* ~Implement s-t Hamiltonian path on rectangular region by Itai, Szwarcfiter and Papadimitriou~
  - [paper](https://www.researchgate.net/publication/220616693_Hamilton_Paths_in_Grid_Graphs)
  - [rust implementation](https://github.com/whatsacomputertho/grid-solver/blob/main/doc/problem-specification.md)
* Try to use sthampath for (2d) Gilbert curve with arbitrary start/endpoints
* West Hubbard paper
* Space colonization algorithm (research and paper)

###### 2025-05-16

* Gilbert paper
  - ~submit PR of local gilbert copy with extenstions back to main repo~
    + ~get graphic of adaptive 3,5,4 for paper and PR~
    + ~move test script to appropriate location~
    + ~create readme with usage etc.~
  - ~add appendix graphics for eccentric split cases~
  - ~add corner case graphics~
  - ~edit~

###### 2025-01-14

* Block Path Consistency optimization
  - label regions as dirty
  - use the AC4Update to help
  - Sokoita is stalled on this optimization as
    it takes 4-5mins per choice on microban.6
* Add contradiction based weighting to cells
  - add a denominator to the cell/block region choice
    that gets incremented the more contradictions it encounters,
    maybe weighted by history
  - interesting to see if this helps Sokoita, simple path and/or
    Forest Micro
* Implement implied global constraint (IGC) additions
  - start with minesweeper (MS) for counts
    + consider using the binary representation to test
  - set inclusion and Sudoku (Su)
  - connectivity
    + start with 'simple' count and test out on small tile set
    + see if the binary representation works out
  - try to connect multiple for Drafts and Dragons (DnD)
* Start the warp weighting technique
* ~Gilbert curve~
  - ~understand the algorithm~
    - ~2d~, ~3d~
  - ~get at least the simple region flux, with directionality~


---

| Rating | Description |
|---|---|
| `0` | low |
| `1` | |
| `2` | |
| `3` | |
| `4` | |
| `5` | |
| `6` | |
| `7` | |
| `8` | |
| `9` | |
| `a` | |
| `b` | |
| `c` | |
| `d` | |
| `e` | |
| `f` | high |

