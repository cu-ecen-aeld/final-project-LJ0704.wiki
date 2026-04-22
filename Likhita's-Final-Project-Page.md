# Overview
This project implements a custom performance benchmarking tool designed to evaluate storage device behavior under different I/O workloads, including sequential and random read/write operations. The system interacts directly with a block device (e.g., NVMe SSD) and measures throughput in terms of bandwidth (MB/s) and data transferred (MiB).

The tool supports configurable test modes such as sequential read, sequential write, random read, and random write. Each workload operates over a specified Logical Block Address (LBA) range and runs for a fixed duration, allowing comparison of storage performance under time-based constraints.

To ensure realistic performance measurement, the implementation uses aligned buffers and direct I/O (O_DIRECT) to bypass caching effects. This helps expose actual device-level performance characteristics rather than OS-level cache behavior.

The project also includes partition management and a command interface for executing workload tests, making it suitable for analyzing SSD behavior, understanding I/O patterns, and studying the impact of sequential vs random access on storage throughput.

See https://github.com/cu-ecen-aeld/final-project-zanemcmorris/wiki/Project-Overview for more information on the project
## Video Outline
See <[TODO: insert link to video](https://drive.google.com/file/d/1Gzpwy3n9MbgUDTiFVzx1qjjz5c8WknAJ/view?usp=sharing)>

## The video demonstrates:
Setup for Buildroot for RPi 5 
Demo for Performance Test
Code review for Performance Test (Sequential Read, Sequential Write, Random Read, Random Write)
FIO vs Performance Test results observed

## Challenges
 My most difficult challenge when implementing this project were:
1. Setting up Buildroot for RPi5
I have followed a blog to setup buildroot which mentioned to checkout 2024.11 buildroot. 
After changing the deconfig to fetch rpi-5 module and building the SD Card image for rpi 5, rufus was used to flash the image to the SD Card. 
While booting up the image the error below popped up
****Asynchronous SError interrupt issue causing Kernel Panic****
This was because the config.txt was missing the dtb which is device tree blob, where I have added the fix to it in my github repo()
https://github.com/LJ0704/rpi-5-buildroot

It is better to use the latest buildroot setup

2. Analyzing Performance test because sequential writes have lower through put (this was a code feature where if can write lower than 512 bytes)\

3. Buildroot setup with nvme, parted since there were submodules for x86 and were also added as buildroot modules . So there were conflicts in build setup.
...
## Lessons Learned
The most important topics I learned from this project were:
1. Do cross compilation before hand 
2. Importance of memory alignment and direct I/O in performance systems
3. Sequential vs random access behavior in SSDs
4. System-level debugging using logs and performance metrics
...