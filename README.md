# Dynamic Memory Allocator

## Project Overview
A dynamic memory allocator developed in C as part of the University of Washington's CSE 351 Computer Organization and Systems course, extended with heap consistency checks.

## Technical Features
- Explicit doubly linked free list
- First-fit allocation strategy
- Block splitting and immediate coalescing
- Boundary tags and 8-byte memory alignment
- Heap consistency checker
- Memory fragmentation management

## Heap Consistency Checker
Added checks designed to detect:
- Invalid block sizes
- Incorrect preceding allocation tags
- Header and footer mismatches
- Consecutive free blocks

## Benchmark Results
- Performance index: 90/100
- Memory utilization: 83%
- Throughput score: 40/40
- Benchmark tests passed: 9/9
- Total operations tested: 83,570

## Technologies and Tools
- C
- Linux
- GCC
- Makefile
- SSH
- Systems programming

## Build and Test
Run on the UW Attu Linux environment:

```bash
make
./mdriver -V
```

## Future Improvements
- Independently validate the heap consistency checker
- Explore alternative allocation strategies
- Reduce memory fragmentation
- Improve memory utilization

## Academic Notice
This project originated from UW CSE 351 coursework and contains course-provided materials. Source code is kept private in accordance with applicable course policies.
