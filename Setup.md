# Packages
UFOMap is a single package that can be built as a standalone CMake project or with Catkin for easy integration with [ROS](https://www.ros.org/). It utilizes C++17 and the different execution policies, so a modern C++ compiler is required.

# Dependencies
There are only two dependencies. If there is a huge desire for these to be optional dependencies, we can make it happen.

### [Threading Building Blocks](https://github.com/oneapi-src/oneTBB)
Is needed to be able to use the different [execution policies](https://en.cppreference.com/w/cpp/algorithm/execution_policy_tag_t) introduced in C++17.

To install it run `sudo apt install libtbb-dev`.

### [LZ4](https://github.com/lz4/lz4)
This is a fast compression algorithm that can be used to compress/decompress UFOMap maps when either saving/loading them to/from disk or when sending them between different ROS nodes.

This should be available by default in Ubuntu.

# Installation
Installation instruction for Ubuntu 20.04 with GNU C++ compiler version 10.2.0 as a ROS package.

Make sure you have installed [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu) (`desktop-full` is recommended).

```bash
sudo apt install libtbb-dev


# Data Repository
# ROS Integration
