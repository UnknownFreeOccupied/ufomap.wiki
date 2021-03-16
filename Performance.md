# Integrator Performance
| Method        | Voxel size (cm) | Time (ms)     |
| ------------- |:---------------:| -------------:|
| UFOMap        | 16              | 4.98 ± 1.30   |
| OctoMap       |                 | 5.52 ± 1.66   |
|               |                 |               |
| UFOMap        |                 | 12.3 ± 7.4    |
| OctoMap       |   8             | 16.3 ± 10.4   |
| UFOMap fast   |                 | 6.5 ± 2.2     |
|               |                 |               |
| UFOMap        |                 | 60.9 ± 44.7   |
| OctoMap       |   4             | 104.6 ± 82.2  |
| UFOMap fast   |                 | 10.9 ± 4.7    |
|               |                 |               |
| UFOMap        |                 | 371 ± 254     |
| OctoMap       |   2             | 745 ± 548     |
| UFOMap fast   |                 | 28 ± 15       |

UFOMap fast is always freeing space at 16 cm voxel size in this case.

Performed on the [cow dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=iros2017).

# Memory Consumption
| Dataset         | Voxel size (cm) | UFOMap (MB) | OctoMap (MB) |
| --------------- |:---------------:|:-----------:|:------------:|
| FR-078 tidyup   | 5               | 7.42        | 21.49        |
| FR-079 corridor | 5               | 19.70       | 51.86        |
| Freiburg campus | 20              | 58.71       | 155.46       |
| freiburg1_360   | 2               | 15.98       | 42.05        |
| New College     | 20              | 29.41       | 75.40        |

Performed on the [OctoMap 3D scan dataset](http://ais.informatik.uni-freiburg.de/projects/datasets/octomap/).