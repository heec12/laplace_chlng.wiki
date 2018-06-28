Here we log our efforts to achieve good performance of the Laplace code using hybrid parallelization.
# Loop-level parallelization
The most time-consuming loops have been parallelized with OpenMP and OpenACC already.
# Target hardware configuration
Each RSM_GPU node has 2 Intel Haswell (E5-2695 v3) CPUs, 14 cores/CPU, 2.3 - 3.3 GHz
[from bridges user manual](https://portal.xsede.org/psc-bridges).
So, 4 nodes have 4x2x14 = 112 cores.

# Domain-decomposition by MPI
The working code, 'laplace-mpi-sol.c,' is hard-wired to decompose the domain into 4 sub-domains along only one dimension.
So, the first task would have to be to find a generic way of optimally decomposing the domain with 10k x 10k nodes.

The tentative work plan is as follows:
1. Find a decomposition algorithm
   - We are going to assume that n x n cores are used.
   - We need to find out the maximum number of usable cores on 4 nodes of bridges.
1. Construct ghost nodes in each sub-domain.
1. Synchronize ghost nodes using a proper type of MPI send and recerive.
1. Test the MPI performance.
1. See if bringing in the loop-level parallelization would further accelerate the code.

## Preliminary performance data
- 1k x 1k results measured on **ptah** with the executable created by `mpicc -o ./laplace_MPI -lm -O2 ./laplace_MPI.c`

| proc  |   run time (s) |  speedup (= 1-core run time / n-core run time) |
| ----- | ----- | ----- |
|   1   |          17    |                           |
|   4   |          5     |           3.4 (ideal: 4)  |
|   9   |          2.3   |           7.4 (9)         |
|  16   |          1.3   |          11 (16)          |

- 10k x 10k results measured on **ptah** with the executable created by `mpicc -o laplace_MPI laplace_MPI.c -lm -O2`

| proc  |   run time (s) |  speedup (= 1-core run time / n-core run time) |
| ----- | ----- | ----- |
|   1   |          2025.08    |                           |
|   4   |          541.95     |           3.7 (ideal: 4)  |
|   9   |          352.33   |           5.7 (9)         |
|  16   |          302.915   |          6.7 (16)          |

- 10k x 10k results measured on **bridges** with the executable created by `mpicc -o laplace_MPI laplace_MPI.c`

| proc  |   run time (s) |  speedup (= 1-core run time / n-core run time) |
| ----- | ----- | ----- |
|   1   |          killed since computations using more than 1800 cpu seconds   |              |
|   4   |          565.773   |              |
|   9   |          266.673   |              |
|  16   |          183.182   |              |
|  25   |          238.590   |              | 


: It seems we got a scalable speed up on Bridges up to 16 cores. At 25 core, the performance deviated from the expected run time. Seun think it is because we're just using 1 node. Babo👎 
