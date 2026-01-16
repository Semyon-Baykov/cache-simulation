# Cache Simulation and Analysis

This project presents a C++ based cache simulator designed to analyze the performance of various cache memory configurations. It processes memory access trace files to calculate hit rates, providing insights into the efficiency of different cache designs.

## Features

The simulator supports a range of configurable cache parameters:

*   **Cache Size:** Configurable cache sizes, typically in powers of 2.
*   **Line Size (Block Size):** Adjustable block sizes, also in powers of 2.
*   **Associativity:** Supports direct-mapped, N-way set-associative (e.g., 2-way, 4-way, 8-way), and fully associative cache organizations.
*   **Replacement Policies:** Implements both Least Recently Used (LRU) and First-In, First-Out (FIFO) replacement algorithms.

## Project Files

*   `main.cpp`: The core C++ source code for the cache simulator.
*   `gcc.trace`: An example memory access trace file used for simulation input. Each line typically contains an access type (load/store) and a memory address.
*   `baykov_cache_simulation_report.pdf`: A detailed report analyzing the simulation results, discussing the impact of various cache parameters on hit rate, and summarizing key findings regarding cache performance.

## Usage

The simulator is an interactive console application. To run the simulation:

1.  Compile `main.cpp` using a C++ compiler (e.g., g++):
    ```bash
    g++ main.cpp -o main
    ```
2.  Execute the compiled program:
    ```bash
    ./main
    ```
3.  Follow the on-screen prompts to configure cache parameters such as cache size, line size, associativity, and replacement policy.
4.  The simulator will then process the `gcc.trace` file (or a specified trace file) and output the calculated hit rate.

## Analysis and Report

The `baykov_cache_simulation_report.pdf` provides a comprehensive analysis of the cache simulator's output under different configurations. It explores:

*   The impact of cache associativity on hit rate.
*   The relationship between cache size and hit rate.
*   The influence of LRU vs. FIFO replacement policies.
*   The relationship between line size and hit rate.

This report serves as a valuable resource for understanding the trade-offs and performance characteristics of various cache designs.
