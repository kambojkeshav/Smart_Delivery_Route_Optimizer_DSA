# Smart Delivery Route Optimizer

**DSA Capstone Project** | Graph and Optimization Algorithms for Delivery Routing and Scheduling

A menu-driven Python program that models delivery locations as a weighted graph and plans deliveries using Dijkstra, BFS/DFS, a Min-Heap priority queue and greedy scheduling.

**Language:** Python 3

## Problem Statement

A delivery company has to decide which route to take between locations and in what order to serve the pending orders. Doing this by hand is slow and mistakes are easy to make. This project builds a system that finds shortest routes and good delivery schedules using graph and optimization algorithms.

## Features

| Option | Feature |
|---|---|
| 1 | Display delivery network |
| 2 | Shortest route (Dijkstra) with route map |
| 3 | BFS traversal |
| 4 | DFS traversal |
| 5 | Priority deliveries (Min-Heap) |
| 6 | Greedy delivery scheduling |
| 7 | Performance analysis |
| 8 | Exit |

- Case-insensitive names, aliases like `Gurugram` accepted.
- Handles disconnected networks and loads custom networks from CSV.
- Full input validation.

## Data Structures

Adjacency list (graph), `dict`/`set` (hashing), `heapq` (Min-Heap), `deque` (BFS queue), recursion (DFS), lists (routes and schedules).

## Optimization Results

| Algorithm | Before | After | Result at 1000 locations / requests |
|---|---|---|---|
| Dijkstra | O(V^2 + E) | O((V + E) log V) | 36.12 ms -> 1.02 ms |
| BFS | O(V^2 + E) | O(V + E) | 24.01 ms -> 0.28 ms |
| Greedy scheduling | O(n^2) | O(n log n) | 161.6x faster |

## Project Structure

```
Source_Code/   main.py, graph.py, shortest_path.py, graph_traversal.py,
               delivery_scheduler.py, performance.py, scalability_test.py, visualization.py
test_data/     default_network.csv, deliveries.csv, disconnected_network.csv, invalid_rows_network.csv
tests/         test_cases.py
output/        route maps, charts, output_trace.txt
```

## How to Run

```bash
pip install matplotlib
cd Source_Code
python main.py
python main.py --network ../test_data/disconnected_network.csv   # custom network
python -m unittest tests/test_cases.py -v                        # run tests
```

## Testing

20 documented test cases (valid, invalid, boundary, disconnected, graph size). All 28 automated unit tests pass.

## Limitations and Future Scope

Uses a simulated network and a single vehicle, with data kept in memory. Future work: real map and traffic APIs, multi-vehicle routing, A* search, database and web interface.
