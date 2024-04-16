# Advanced Tools: DDR4 vs DDR5
This project is for the _'Advanced Tools'_ course of _Saxion's Creative Media & Game Technologies_. In this project, the speed of DDR5 memory is tested against its predecessor DDR4 memory, specifically where DDR5 gets significantly faster than DDR4. To achieve this, Intel's [Memory Bandwidth Benchmarks](https://github.com/intel/memory-bandwidth-benchmarks) (MBB) will be rewritten to be single-threaded and compiled with g++ instead of Intel’s compiler.

## Preparation
As mentioned above the first step of this project is to rewrite the MBB, this will be done on a Linux-based machine. Once the test program has been written, the results will be stored in a JSON file. To easily create a JSON file [nlohmann's JSON library](https://github.com/nlohmann/json) will be utilized. After a bit of research the [matplotlib](https://matplotlib.org/) seemed like the best way to automatically crunch these large data files and create a chart from this data. 

### Big O Notation
In computer science, the big o notation is frequently used to denote the complexity of an algorithm. Four arrays with `n` items each are created by this program, and they will be modified `m` times. This suggests that the space complexity is `O(n)` since the program's input determines the array size. The program has `O(n * m)` time complexity since a nested loop iterates over the array size. 

## Testing
The tests are conducted on Windows-10-based machines. The first test of the DDR5 machine was done with one stick of 16 GB, however running memory in a single channel could decrease its performance. So the ddr5 tests are run twice, once in a single channel and once in a dual channel. 

### Computer Configurations
- DDR4
	* CPU: AMD Ryzen 5 3600
	* RAM: 2*8 GB 3600mhz
- DDR5 single channel
	* CPU: AMD Ryzen 5 7600x
	* RAM: 16 GB 5200mhz
- DDR5 dual channel 
	* CPU: AMD Ryzen 5 7600x
	* RAM: 2*8 GB 5200mhz


## Test Results
The [complete results](https://github.com/mathias-bevers/term2.3-advanced-tools/tree/main/full_results) in JSON format will be available in a folder that is published in the repository. 

### Total times
**Array Size = 10**
|  |10|1000|10000|
|---|---|---|---|
|ddr4|0.00|0.00|10.47|
|ddr5_dc|0.00|0.00|4.27|
|ddr5_sc|0.00|0.01|4.49|

**Array Size = 10k**
|  |10|1000|10000|
|---|---|---|---|
|ddr4|0.00|0.09|107.02|
|ddr5_dc|0.00|0.05|43.18|
|ddr5_sc|0.00|0.05|45.56|

**Array Size = 10m**
|  |10|1000|10000|
|---|---|---|---|
|ddr4|0.03|1.06|1085.45|
|ddr5_dc|0.01|0.45|436.21|
|ddr5_sc|0.01|0.46|459.65|


### Box plots
For some tests, the completion rate was too quick for the computer to determine the time. These are the box plots of the measurable ones.

***
**DDR4**
| ![ddr4_i100_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr4_i100_s10m_graph.png) | ![ddr4_i1k_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr4_i1k_s10m_graph.png) |
|:--:|:--:| 
| iterations: 100, array_size: 10.000.000 | iterations: 1.000, array_size: 10.000.000 |
***
**DDR5 dual channel**
| ![ddr5_dc_i100_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr5_dc_i100_s10m_graph.png) | ![ddr5_dc_i1k_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr5_dc_i1k_s10m_graph.png) |
|:--:|:--:| 
| iterations: 100, array_size: 10.000.000 | iterations: 1.000, array_size: 10.000.000 |

***
**DDR5 single channel**
| ![ddr5_sc_i100_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr5_sc_i100_s10m_graph.png) | ![ddr5_sc_i1k_s10m_graph](https://github.com/mathias-bevers/term2.3-advanced-tools/blob/main/wiki/images/ddr5_sc_i1k_s10m_graph.png) |
|:--:|:--:| 
| iterations: 100, array_size: 10.000.000 | iterations: 1.000, array_size: 10.000.000 |
***

## Conclution
As expected, DDR5 undoubtedly outperforms DDR4. In this test environment, it outperforms it by grossly **225%**. To recreate the DD4 machine the cost would average around €235<sup>1</sup>. This would allow the DD5 machine to cost up to €530 to be its money's worth. Currently, the cost to recreate the DDR5 machine averages at €390<sup>1</sup>. This would make DDR5 score far above DDR4 with performance and price!

<sup>1</sup>: as of 16/04/2024, this only includes the motherboard, cpu, and memory. prices source [tweakers](https://www.tweakers.net)
