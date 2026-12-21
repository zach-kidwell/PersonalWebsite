---
title: Adaptive CPU scheduling
weight: 3
summary: I built a C++ simulator to test how adjusting CPU time slices affects response time and context switching.
---
I built a discrete-event simulator in C++ to compare scheduling policies. My version of Round Robin adjusts each time slice based on past CPU bursts and the number of processes waiting.

Across 20 workloads of 100 processes each, the adaptive policy reduced average response time by 36.9% and context switches by 36.2% compared with a fixed 4 ms time slice. The trade-off was a 15.4% increase in average turnaround time.
