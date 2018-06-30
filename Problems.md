# Webpages to refer

Bridges User Guide : https://portal.xsede.org/psc-bridges#jobs:interactive:interact

# What we tried so far & Error messages
## Interact -n -16
[hchoi4@r197 laplace_chlng]$ interact -n 16

A command prompt will appear when your session begins
"Ctrl+d" or "exit" will end your session

[hchoi4@r197 laplace_chlng]$ mpicc -acc -mp laplace_hybrd.c

[hchoi4@r197 laplace_chlng]$ mpirun -n 16 a.out

--------------------------------------------------------------------------
There are not enough slots available in the system to satisfy the 16 slots
that were requested by the application:
  a.out

Either request fewer slots for your application, or make more slots available
for use.

--------------------------------------------------------------------------

: In Interact -n -16 case, it only executes when -n lesser than 4.

## Interact -N -4

[hchoi4@br006 laplace_chlng]$ interact -N 4

A command prompt will appear when your session begins
"Ctrl+d" or "exit" will end your session

srun: job 3182138 queued and waiting for resources

srun: job 3182138 has been allocated resources

[hchoi4@r345 laplace_chlng]$ mpicc -acc -mp laplace_hybrd.c

[hchoi4@r345 laplace_chlng]$ mpirun -n 16 a.out

--------------------------------------------------------------------------
There are not enough slots available in the system to satisfy the 16 slots
that were requested by the application:
  a.out

Either request fewer slots for your application, or make more slots available
for use.

--------------------------------------------------------------------------

## Using sbatch

[hchoi4@br006 laplace_chlng]$ mpicc laplace_MPI.c -fast

[hchoi4@br006 laplace_chlng]$ sbatch gpu.job

Submitted batch job 3182332

[hchoi4@br006 laplace_chlng]$ sbatch ls

sbatch: error: This does not look like a batch script.  The first

sbatch: error: line must start with #! followed by the path to an interpreter.

sbatch: error: For instance: #!/bin/sh

: Even this 'gpu.job' is started as #!/bin/bash, it complains like this.