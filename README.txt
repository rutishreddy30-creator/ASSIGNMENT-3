# 🚀 Intelligent Path Planning using Search Algorithms

## 📌 Project Summary

This project explores how different search algorithms are applied to solve real-world navigation problems. It includes:

* Shortest path computation between cities
* Grid-based navigation for UGV (Unmanned Ground Vehicle)
* Handling of changing environments using dynamic replanning

---

## 📂 Project Components

### 🔹 1. `dijkstra.py`

* Computes shortest route between cities
* Uses weighted graph representation
* Outputs optimal path and total distance

---

### 🔹 2. `indiancities_throughroads.csv`

* Stores city connections and distances
* Acts as input dataset for graph construction

---

### 🔹 3. `ugv_static.py`

* Simulates a grid-based environment
* Obstacles are fixed and known
* Uses A* algorithm for navigation

---

### 🔹 4. `ugv_dynamic.py`

* Simulates a changing environment
* Obstacles may appear during movement
* Path is updated dynamically using replanning concepts

---

## ⚙️ Techniques Implemented

### 🔸 Dijkstra’s Algorithm

* Determines shortest path in a weighted network
* Guarantees optimal solution

---

### 🔸 A* Search Algorithm

* Combines actual cost and heuristic estimate
* Uses:

  * g(n): cost from start
  * h(n): estimated cost to goal

---

### 🔸 Dynamic Path Adjustment (D* Concept)

* Recalculates path when environment changes
* Avoids full recomputation
* Improves efficiency in dynamic scenarios

---

## 📊 Performance Metrics

The system is evaluated based on:

* Distance of final path
* Computation efficiency
* Number of explored nodes
* Adaptability to environment changes

---

## ▶️ Execution Guide

### Run shortest path (cities)

```bash
python dijkstra.py
```

### Run UGV in static environment

```bash
python ugv_static.py
```

### Run UGV with dynamic obstacles

```bash
python ugv_dynamic.py
```

---

##  Dependencies

* Python 3.x
* Optional libraries:

  * numpy
  * matplotlib (for visualization)

