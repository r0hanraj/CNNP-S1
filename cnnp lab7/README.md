# I/O Model Comparison and Memory Budget Analysis (Computer Networks)

Files
- servers.py    four echo servers: fork, thread, select, epoll
- loadgen.py    the common workload (clients)
- benchmark.py  MAIN PROGRAM - runs everything, measures memory/CPU/latency
- average.py    averages repeated runs
- sample_output_from_author.txt  example output (NOT your results)

Needs Linux (fork, epoll, /proc) and Python 3.8+. No pip packages.
Windows -> WSL2 Ubuntu. macOS -> Multipass Ubuntu VM. Linux -> native.

Quick start (inside a Linux terminal, in this folder)
    python3 benchmark.py --conns 20 50 --requests 20
    python3 benchmark.py --out results_run1 2>&1 | tee output_run1.txt
    python3 average.py
