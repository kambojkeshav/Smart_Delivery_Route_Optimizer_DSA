# Smart Delivery Route Optimizer

**DSA Capstone Project** | Graph and Optimization Algorithms for Delivery Routing and Scheduling

A menu-driven Python program that models delivery locations as a weighted graph and plans deliveries using Dijkstra, BFS/DFS, a Min-Heap priority queue and greedy scheduling.

## Problem Statement

A delivery company has to decide which route to take between locations and in what order to serve the pending orders. Doing this by hand is slow and mistakes are easy to make. This project builds a system that finds shortest routes and good delivery schedules using graph and optimization algorithms.

## Objectives

- Represent delivery locations and roads as a weighted graph.
- Find the shortest route between two locations using Dijkstra's algorithm.
- Explore the network using BFS and DFS.
- Manage delivery requests by urgency using a Min-Heap priority queue.
- Schedule deliveries with a greedy strategy based on priority and distance.
- Optimize the algorithms and compare run time for different graph sizes.
- Show the optimized routes and performance results as pictures and charts.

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

## Data Structures

Adjacency list (graph), `dict`/`set` (hashing), `heapq` (Min-Heap), `deque` (BFS queue), recursion (DFS), lists (routes and schedules).

## Project Structure

```
Source_Code/   main.py, graph.py, shortest_path.py, graph_traversal.py,
               delivery_scheduler.py, performance.py, scalability_test.py, visualization.py
test_data/     default_network.csv, deliveries.csv, disconnected_network.csv, invalid_rows_network.csv
output/        route maps, charts, output_trace.txt
```

## How to Run

```bash
pip install matplotlib
cd Source_Code
python main.py
```

To load a custom network from a CSV file:

```bash
python main.py --network ../test_data/disconnected_network.csv
```

## Limitations and Future Scope

Uses a simulated network and a single vehicle, with data kept in memory. Future work: real map and traffic APIs, multi-vehicle routing, A* search, database and web interface.
