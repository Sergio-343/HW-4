# HW-4
## Graphs Package - graphs_Sergio_343

This is a Python library for working with graphs, including an implementation of **Dijkstra's shortest path algorithm**. The main goal of this project is to package code in a standardized format that can be installed via pip and used in other Python projects.


## Repository Structure

src/
    ├–– data/
    │   ├── example1.txt
    │   ├── example2.txt
    │   └── example3.txt
    ├── graphs_Sergio_343/
    │   ├── init.py
    │   ├── heapq.py
    │   └── sp.py
    |–– pyproject.toml
    ├── test.py
README.md
- graphs_Sergio_343 — the package containing Python modules.  
- sp.py — contains Dijkstra's algorithm.  
- heapq.py — supporting data structures.  
- test.py — test the package using sample .txt files.  
- data/ — folder containing example graph .txt files.


## Installation

You can install the package directly from PyPI:

pip3 install graphs-Sergio-343

## Testing with provided .txt graph files

cd src
python3 test.py data/example1.txt 

## Using package within Python

python3 to enter python then copy and paste
the following:

from graphs_Sergio_343 import sp
import sys

if __name__ == '__main__':
    
    if len(sys.argv) != 2:
        print(f'Use: {sys.argv[0]} graph_file')
        sys.exit(1)

    graph = {}
    with open(sys.argv[1], 'rt') as f:
        f.readline() # skip first line
        for line in f:
            line = line.strip()
            s, d, w = line.split()
            s = int(s)
            d = int(d)
            w = int(w)
            if s not in graph:
                graph[s] = {}
            graph[s][d] = w
    
    s = 0
    dist, path = sp.dijkstra(graph, s)
    print(f'Shortest distances from {s}:')
    print(dist)
    for d in path: 
        print(f'spf to {d}: {path[d]}')





