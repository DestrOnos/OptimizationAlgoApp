# EVGridOptimizer

A Python desktop application for planning and optimizing electric vehicle (EV) charging station infrastructure across Moroccan cities using nine operations research algorithms.

Built as an academic project at **École Mohammadia d'Ingénieurs (EMI)**, Casablanca.

---

## Overview

EVGridOptimizer models an EV charging network across five Moroccan cities and applies a comprehensive suite of optimization algorithms to solve real-world infrastructure planning problems: from minimizing deployment costs, to finding shortest charging routes, to scheduling installation projects.

The application features a Tkinter-based GUI with an interactive results dashboard that visualizes each algorithm's output.

---

## Features

- **9 optimization algorithms** covering linear programming, graph theory, flow networks, and scheduling
- **Interactive GUI** built with Python Tkinter
- **Results dashboard** displaying outputs per algorithm with visual feedback
- **5-city Moroccan network** modeled as a weighted graph (nodes = cities, edges = roads/connections)
- **Packaged as a standalone Windows executable** via PyInstaller — no Python installation required

---

## Algorithms Implemented

| # | Algorithm | Problem Solved |
|---|-----------|----------------|
| 1 | **Simplexe** | Linear programming — minimize deployment cost subject to constraints |
| 2 | **Welsh-Powell** | Graph coloring — assign non-conflicting zones to charging stations |
| 3 | **Dijkstra** | Shortest path — find the fastest route between charging stations |
| 4 | **Kruskal** | Minimum spanning tree — build the lowest-cost backbone network |
| 5 | **Bellman-Ford** | Shortest path with negative weights / anomaly detection |
| 6 | **Ford-Fulkerson** | Maximum flow — determine peak charging capacity across the network |
| 7 | **CPM (Critical Path Method)** | Project scheduling — plan the installation timeline |
| 8 | **Moindre Coût (Least Cost)** | Transportation problem — minimize distribution costs |
| 9 | **Nord-Ouest (Northwest Corner)** | Transportation problem — initial feasible solution |

---

## City Network

The application models a five-city EV charging scenario across Morocco:

| City | Role in Network |
|------|----------------|
| Casablanca | Hub / high-demand node |
| Rabat | Administrative center node |
| Fès | Northern inland node |
| Marrakech | Southern node |
| Tanger | Northern coastal node |

---

## Installation & Usage

### Run the executable (Windows)

No installation needed. Simply double-click:

```
EVGridOptimizer.exe
```

> Requires Windows 10 or later (x86-64). The runtime is self-contained.

### Run from source

**Prerequisites:**

```bash
pip install tkinter matplotlib numpy pandas scipy
```

**Launch:**

```bash
python main.py
```

---

## Project Structure (Source)

```
EVGridOptimizer/
├── main.py                  # Application entry point
├── gui/
│   ├── app.py               # Main window and navigation
│   └── dashboard.py         # Results visualization dashboard
├── algorithms/
│   ├── simplexe.py
│   ├── welsh_powell.py
│   ├── dijkstra.py
│   ├── kruskal.py
│   ├── bellman_ford.py
│   ├── ford_fulkerson.py
│   ├── cpm.py
│   ├── moindre_cout.py
│   └── nord_ouest.py
├── data/
│   └── network.py           # City graph and problem data
└── requirements.txt
```

---

## Academic Context

**Institution:** École Mohammadia d'Ingénieurs (EMI), Casablanca, Morocco  
**Course:** Recherche Opérationnelle / Operations Research  
**Scope:** Application of OR algorithms to a real-world EV infrastructure scenario

---

## Technologies

- **Language:** Python 3.x
- **GUI:** Tkinter + ttk
- **Visualization:** Matplotlib
- **Numerics:** NumPy, SciPy
- **Packaging:** PyInstaller (Windows executable)

---

## License

Academic project — for educational use only.
