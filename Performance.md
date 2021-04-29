# Integrator
UFOMap introduced a new fast integrator. This integrator is freeing space at a higher level in the octree, making it significantly faster while still preserving the occupied space.

| Method                               | Voxel size (cm) | Time (ms)                                     |
| ------------------------------------ |:---------------:| ---------------------------------------------:|
| UFOMap <br> OctoMap                  | 16              | **4.98 ± 1.30** <br> 5.52 ± 1.66                  |
|                                      |                 |                                               |
| UFOMap <br> UFOMap fast <br> OctoMap | 8               | **12.3 ± 7.4** <br> **6.5 ± 2.2** <br> 16.3 ± 10.4    |
|                                      |                 |                                               |
| UFOMap <br> UFOMap fast <br> OctoMap | 4               | **60.9 ± 44.7** <br> **10.9 ± 4.7** <br> 104.6 ± 82.2 |
|                                      |                 |                                               |
| UFOMap <br> UFOMap fast <br> OctoMap | 2               | **371 ± 254** <br> **28 ± 15** <br> 745 ± 548         |

UFOMap fast is always freeing space at 16 cm voxel size in this case.

Performed on the [cow dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=iros2017).

# Memory Consumption
UFOMap differentiates between inner nodes and leaf nodes and is packing the nodes more densly. This means UFOMap uses less memory compared to OctoMap.

| Dataset         | Voxel size (cm) | UFOMap (MiB) | OctoMap (MiB) |
| --------------- |:---------------:|:-----------:|:------------:|
| FR-078 tidyup   | 5               | 7.42        | 21.49        |
| FR-079 corridor | 5               | 19.70       | 51.86        |
| Freiburg campus | 20              | 58.71       | 155.46       |
| freiburg1_360   | 2               | 15.98       | 42.05        |
| New College     | 20              | 29.41       | 75.40        |

Performed on the [OctoMap 3D scan dataset](http://ais.informatik.uni-freiburg.de/projects/datasets/octomap/).


# Number of Nodes
UFOMap's explicit representation of unknown space means it has more nodes in total compared to OctoMap. However, as seen in [Memory Consumption](https://github.com/UnknownFreeOccupied/ufomap/wiki/Performance#memory-consumption) above, it still uses less memory.

| Dataset         | Voxel size (cm) | UFOMap      | OctoMap      |
| --------------- |:---------------:|:-----------:|:------------:|
| FR-078 tidyup   | 5               | 1 642 113   | 1 369 165    |
| FR-079 corridor | 5               | 2 823 713   | 1 829 134    |
| Freiburg campus | 20              | 8 402 193   | 5 515 178    |
| freiburg1_360   | 2               | 2 161 849   | 1 547 112    |
| New College     | 20              | 4 157 217   | 2 633 701    |

Performed on the [OctoMap 3D scan dataset](http://ais.informatik.uni-freiburg.de/projects/datasets/octomap/).

# Exploration
Using UFOMap for [RH-NBVP exploration](https://github.com/ethz-asl/nbvplanner) significantly increases the exploration performance.
![Exploration Performance](https://user-images.githubusercontent.com/6604166/111299446-3b941c00-8650-11eb-949d-aaa1dfd07f2e.png)

# More in the Paper
You can read more about [UFOMap in the paper](https://ieeexplore.ieee.org/abstract/document/9158399).

If you use UFOMap in a scientific publication, please cite the following paper:
```latex
@article{duberg2020ufomap,
  author={Daniel Duberg and Patric Jensfelt},
  journal={IEEE Robotics and Automation Letters}, 
  title={{UFOMap}: An Efficient Probabilistic {3D} Mapping Framework That Embraces the Unknown}, 
  year={2020},
  volume={5},
  number={4},
  pages={6411-6418},
  doi={10.1109/LRA.2020.3013861}
}
```