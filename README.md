# Algorithms & Data Structures in C

A collection of C programs solving algorithmic and data-structure problems, covering computational geometry, date arithmetic, dynamic programming-style optimization, and custom data structure design. Each program includes input validation and handles edge cases explicitly.

## Problems

| # | Problem | Core Concepts |
|---|---------|----------------|
| 1 | **Rectangle Validation from Four Points** | Computational geometry, coordinate ordering, input validation |
| 2 | **Alien Message Synchronization** | Pulse/period modeling, synchronization (LCM-style) logic |
| 3 | **Weekday Calculation** | Calendar/date arithmetic, range counting, error handling |
| 4 | **Castle Dominance Area** | Largest-rectangle-in-histogram pattern, grid processing, 2D arrays |
| 5 | **E-shop Review Statistics Analyzer** | Interval/window search for closest target sum, date range output |
| 8 | **Sparse Matrix Operations** | Linked-list-based sparse matrix representation, row/column ordering |

## Details

### 1. Rectangle Validation from Four Points
Determines whether four given 2D points form a valid rectangle, requiring the points to be ordered correctly along the perimeter. Invalid inputs produce a clear error message rather than silently failing.

### 2. Alien Message Synchronization
Given messages represented as lowercase strings (each character = a pulse of a distinct length), computes when the pulses synchronize. Outputs a specific message when synchronization is impossible. Includes input validation.

### 3. Weekday Calculation
Two functions: one checks whether a given date falls on a weekday, the other counts weekdays within a date range. Validates year/month/day combinations and reports specific errors for invalid dates.

### 4. Castle Dominance Area Calculation
Given an n×n grid of tile elevations, calculates for each castle tile the largest rectangular area in which it is the highest point. Results are stored in a 2D array — a variant of the classic "largest rectangle" problem applied to a grid.

### 5. E-shop Review Statistics Analyzer
Analyzes a sequence of review ratings and finds the contiguous interval whose total rating is closest to a target value. Outputs the start and end dates of that interval. Flags invalid review data formats.

### 8. Sparse Matrix Functions
Implements sparse matrix operations using a singly linked list representation (rather than a dense 2D array), keeping rows and columns in ascending order for efficient traversal and updates.

## Notes

These were completed as part of university coursework and were, frankly, some of the hardest assignments in the program — particularly the geometry and dominance-area problems. Each solution emphasizes correctness on edge cases and clear error handling over minimal code.
