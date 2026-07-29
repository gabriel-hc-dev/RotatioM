[Português](README.pt-BR.md)
# RotatioM

RotatioM is a CS2 route analysis project that uses graph algorithms to compare movement paths between positions on a map.

The main idea is to represent parts of a CS2 map as a weighted graph, where relevant positions become vertices and possible movements between them become edges.

The weight of each edge represents the time required to move between two positions.

## Project Goal

The goal of RotatioM is to identify efficient movement routes between different positions in CS2.

The project should be able to compare alternative paths and determine which route has the lowest total movement time.

## Initial Prototype

The first prototype focuses on a small section of Mirage.

The initial problem is:

> What is the fastest route from A Default to Short?

Two possible routes will initially be compared:

```text
A Default -> Connector -> Mid -> Catwalk -> Short
```

```text
A Default -> Firebox -> Jungle -> Window -> Short
```

The names and positions may be adjusted during testing.

## Graph Representation

The map is represented as a weighted graph.

* Vertices represent relevant positions on the map.
* Edges represent possible movements between positions.
* Edge weights represent movement time in seconds.

## MVP Definition

### Node

A node represents a clearly defined position or callout on the map.

Initial nodes:

* Ramp
* A Default
* Firebox
* Connector
* Mid
* Catwalk
* Short
* Jungle
* Window

### Edge

An edge represents a direct movement path between two registered nodes.

For the MVP, each edge stores:

* starting node;
* destination node;
* movement time in seconds.

### Initial Graph Draft

The first graph will contain two alternative routes:

```text
A Default -> Connector -> Mid -> Catwalk -> Short
```

```text
A Default -> Firebox -> Jungle -> Window -> Short
```

## How Route Comparison Works

The total time of a route is calculated by adding the weights of all its edges.

As the graph becomes larger, a shortest-path algorithm such as Dijkstra's algorithm can be used to find the fastest route automatically.

## Project Structure

```text
RotatioM/
├── data/
├── main.py
├── notes.md
└── README.md
└── README.pt-BR.md
```

### `main.py`

Contains the graph representation, route calculations and shortest-path algorithms.

### `data/`

Stores collected route measurements and map information.

### `notes.md`

Contains planning notes, position definitions, testing methods and observations.

## Development Plan

### Phase 1 — Define the Model

* Choose a map and a small region.
* Define the first positions.
* Define possible connections between positions.
* Use movement time as the edge weight.

### Phase 2 — Collect Data

* Create a repeatable in-game testing method.
* Measure each movement multiple times.
* Record the results.
* Calculate an average time for each edge.

### Phase 3 — Implement the Graph

* Represent the graph using an adjacency list.
* Add vertices, edges and movement times.
* Calculate the total time of predefined routes.

### Phase 4 — Find the Fastest Route

* Implement Dijkstra's algorithm.
* Select a starting position and a destination.
* Return the fastest route and its total time.

### Phase 5 — Expand the Project

Possible future improvements include:

* support for more Mirage positions;
* support for additional maps;
* visualization of the graph;
* comparison between running with different weapons;
* route consistency analysis;
* penalties for difficult jumps or risky movements;
* separate routes for Counter-Terrorists and Terrorists;
* an interactive interface for selecting positions.

## Current Status

The project is currently in its initial planning and modeling stage.

The first objective is to create a small working graph containing two alternative routes between A Default and Short on Mirage.

## Technologies

The initial version will use:

* Python;
* weighted graphs;
* adjacency lists;
* Dijkstra's shortest-path algorithm;
* manually collected CS2 movement data.

## Disclaimer

RotatioM is an independent educational project and is not affiliated with or endorsed by Valve Corporation.

Counter-Strike 2 and Mirage are trademarks or properties of their respective owners.
