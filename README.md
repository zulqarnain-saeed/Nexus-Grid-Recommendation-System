# Nexus Grid: Emergency Response and Resource Management

A modular C++ educational simulator that combines data structures and algorithms to model emergency-response dispatch, route planning, inventory management, citizen lookup and log archiving.

**Project context:** Fourth-semester Data Structures coursework.

## What it demonstrates

| Module | Functionality | Core concepts |
| --- | --- | --- |
| Navigation | Represent locations and find routes | Graphs, BFS, DFS, Dijkstra's algorithm |
| Emergency response | Queue and prioritize response requests | Heaps, queues, priority handling |
| Inventory | Store, search and assess resources | Dynamic arrays, BST, AVL trees |
| Citizen lookup | Retrieve records by identifier | Hash tables |
| Archive | Compress and restore logs | Huffman coding |
| System integration | Connect modules and load sample data | C++, modular design, file I/O |

The program is a **simulation**: it does not connect to live emergency services, GPS or hospital systems.

## Technologies

C++11, object-oriented design, graph algorithms, trees, heaps, hashing and text-file storage.

## Getting started

**Prerequisite:** A C++11-compatible compiler such as G++.

From the repository root:

```bash
g++ -std=c++11 main.cpp -o NexusGrid
./NexusGrid
```

On Windows, run `NexusGrid.exe`. Start the executable from the repository root so it can access the sample text files.

## Main files

- `main.cpp` — entry point
- `SystemIntegrator.h` — top-level menu and module integration
- `NavigationSystem.h`, `Graph.h`, `MinHeap.h` — navigation and routing
- `EmergencyDispatcher.h`, `MaxHeap.h`, `Queue.h` — dispatch logic
- `ResourceManager.h`, `AVL.h`, `BST.h`, `HashTable.h` — resource and lookup structures
- `Huffman.h`, `ArchiveSystem.h`, `FileHandler.h` — compression and file utilities
- `map.txt`, `inventory.txt`, `citizens.txt`, `demand_history.txt`, `logs.txt` — sample input data

The current repository keeps source headers and sample files at the **root**, not in separate feature directories.

## Example use

1. Launch the application and load the provided data.
2. Explore the road network or request a shortest route.
3. Register and prioritize an emergency.
4. Search citizen or inventory information.
5. Use the log archive features.

## Limitations and future work

- File-based, single-machine academic simulation, not a live dispatch system
- Input data represents examples rather than verified operational datasets
- Potential future enhancements include tests, a database, a graphical interface and integration APIs

## License

See [LICENSE](./LICENSE) for the repository's licensing terms.
