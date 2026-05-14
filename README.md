# dsaproj
# Comprehensive Hotel Management System 


## 🛠️ Data Structures Implemented

To meet structural requirements, 8 distinct data structures have been interwoven into real-world modules of a hotel workflow:

1. **Array**: Handles static physical data mapping. It manages a fixed suite of numbers (`101` to `105`) and handles active state-tracking for room availability flags.
2. **Linked List**: Tracks real-time transactional booking chronologies. Every check-in appends a new chronological tracking object onto a persistent historic trace log.
3. **Stack (LIFO)**: Implemented within the operational billing dashboard. Allows operators to reverse inadvertent service charges by evaluating the most recent ledger insertions first.
4. **Queue (FIFO)**: Governs customer overflow constraints. When the array capacity threshold is reached, check-in requests are held in a waiting queue to ensure fair allocation.
5. **Heap (Priority Queue)**: Backs the operations ticketing system. Sorts pending service flags natively based on customer tiers (e.g., dispatching resources to VIP tasks ahead of standard ones).
6. **Hash Table**: Drastically speeds up lookups. Maps string-based guest identifiers directly to integer room assignments using separate chaining to mitigate collisions.
7. **Binary Search Tree (BST)**: Acts as an alphabetical organizational index for corporate registries. Sorts client details cleanly via dynamic pointers.
8. **Minimum Spanning Tree (MST - Prim's Algorithm)**: Serves as an analytical optimization widget. It determines the most cost-efficient physical configurations to connect multiple imaginary regional hotel properties.

---

## 🚀 How to Build and Run

### Prerequisites
Make sure you have a working C++ compiler installed on your system (e.g., GCC/g++, Clang, or MSVC).

### Compilation Steps
Open your command terminal, navigate to your project directory, and compile using standard flags:

```bash
g++ -std=c++11 main.cpp -o HotelSystem
