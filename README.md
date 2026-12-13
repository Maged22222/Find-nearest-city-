
# 3D Nearest-Neighbor TSP Visualizer

## Core Idea

This MATLAB project solves and animates the 3D Traveling Salesperson Problem (TSP) using a greedy nearest-neighbor heuristic. It generates random waypoints in a 3D unit cube, computes a sequential tour, and visualizes the agent's real-time trajectory with distinct markers for the start and end points.

## How It Works

1. **Waypoint Generation**: Initializes `n` random 3D city coordinates within $[0, 1]^3$ and computes the full pairwise Euclidean distance matrix.
2. **Plot Initialization**: Configures a 3D figure, plots all cities, and highlights the starting city with a solid black marker.
3. **Greedy Tour Construction**: Iteratively selects the closest unvisited city from the current location and draws the connecting path segment.
4. **Trajectory Animation**: Linearly interpolates the agent's position along each edge over a fixed time interval, rendering its motion in real time.
5. **Tour Closure**: Marks the final visited city in red, connects it back to the starting city to close the loop, and prints the accumulated travel distance.



