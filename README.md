<<<<<<< HEAD
# 3D Nearest-Neighbor TSP Visualizer

## Core Idea

This MATLAB project solves and animates the 3D Traveling Salesperson Problem (TSP) using a greedy nearest-neighbor heuristic. It generates random waypoints in a 3D unit cube, computes a sequential tour, and visualizes the agent's real-time trajectory with distinct markers for the start and end points.

## How It Works

1. **Waypoint Generation**: Initializes `n` random 3D city coordinates within $[0, 1]^3$ and computes the full pairwise Euclidean distance matrix.
2. **Plot Initialization**: Configures a 3D figure, plots all cities, and highlights the starting city with a solid black marker.
3. **Greedy Tour Construction**: Iteratively selects the closest unvisited city from the current location and draws the connecting path segment.
4. **Trajectory Animation**: Linearly interpolates the agent's position along each edge over a fixed time interval, rendering its motion in real time.
5. **Tour Closure**: Marks the final visited city in red, connects it back to the starting city to close the loop, and prints the accumulated travel distance.

## Path Planning Methodology

1. **Spatial Representation**: A set of $N$ waypoints is distributed in three-dimensional Euclidean space, where each waypoint is defined by its position vector $\mathbf{p}_i = [x_i, y_i, z_i]^T \in [0, 1]^3$.
2. **Pairwise Cost Matrix**: The travel cost between any two waypoints $i$ and $j$ is computed using the Euclidean norm:
   $$d_{ij} = \|\mathbf{p}_i - \mathbf{p}_j\|_2$$
3. **Greedy Selection Criterion**: Starting from an initial waypoint, the planner maintains a set of unvisited nodes $U$ and selects the next waypoint $j^*$ from the current node $i$ by minimizing immediate travel distance:
   $$j^* = \arg\min_{j \in U} d_{ij}$$
4. **Linear Trajectory Interpolation**: Between consecutive waypoints $\mathbf{p}_i$ and $\mathbf{p}_{j^*}$, the agent's continuous position over segment duration $T$ is interpolated as a function of elapsed time $t \in [0, T]$:
   $$\mathbf{p}(t) = \mathbf{p}_i + \frac{t}{T}(\mathbf{p}_{j^*} - \mathbf{p}_i)$$

## Usage

1. Open MATLAB and navigate to the repository directory.
2. Run the main simulation script from the MATLAB Command Window:
   ```matlab
   annimation_of_plots
   ```
3. **Configurable Parameters** (in `annimation_of_plots.m`):
   - `n`: Number of 3D cities to generate (default: `10`).
   - Segment animation duration: Time in seconds spent interpolating each edge (default: `1.5`).
=======
This code is used to animate selecting nearest city to each other without any algorithm. 
>>>>>>> 97462a2f1e28f9484a9467a918a4e0d245b18a1d
