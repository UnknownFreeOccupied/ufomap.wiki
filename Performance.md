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
