# Processes vs. Threads: Performance Comparison & Analysis

This project was developed to understand concurrency concepts in operating systems and to observe the performance differences between Processes and Threads.

## 🚀 Project Overview

In this project, the sum of numbers from 1 to 100,000,000 was calculated using two different approaches:

1. **Multi-threading:**  
   The workload was divided into 4 parallel threads using the POSIX `pthread` library.

2. **Multi-processing:**  
   The workload was divided into 4 independent processes using the Windows `CreateProcess` API, and the results were combined through file-based IPC communication.

## 📊 Experimental Results

The following average results were obtained under the same hardware and workload conditions:

| Method | Execution Time | Memory Structure |
| :--- | :--- | :--- |
| **Thread** | ~0.03 s | Shared Memory |
| **Process** | ~0.15 s | Independent Memory |

Thread-based execution was observed to be significantly faster due to lower process creation cost and faster context switching.

## 📂 File Structure

- `thread_sum.c` → Thread-based implementation
- `process_main.c` → Main process manager program
- `worker.c` → Worker process implementation
- `Project_Report.pdf` → Detailed theoretical and performance analysis

## 🛠️ Compilation

```bash
# Thread version
gcc thread_sum.c -lpthread -o thread_sum

# Process version
gcc process_main.c -o process_main
gcc worker.c -o worker
```

## ▶️ Execution

```bash
./thread_sum
./process_main
```

## 📘 Concepts Covered

- Processes vs Threads
- Parallel Programming
- Context Switching
- Inter-Process Communication (IPC)
- CPU Utilization
- Operating Systems Fundamentals

## 👤 Author

Bengisu Hakverdioğlu
