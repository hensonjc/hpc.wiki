# What is HPC?

HPC stands for **High-Performance Computing**. It means using many powerful computers together to solve problems that would take too long, or be too big, for a single laptop or desktop.

## Why use HPC?

- **Speed:** a job that takes days on your laptop might take hours across many machines.
- **Scale:** you can run hundreds of similar jobs at the same time.
- **Memory and storage:** cluster machines often have far more RAM and disk space than a personal computer.
- **Special hardware:** some clusters have GPUs or other accelerators.

## Key terms

| Term | Meaning |
|---|---|
| **Cluster** | A group of connected computers that work together |
| **Node** | One computer in the cluster |
| **Login node** (or submit node) | The machine you connect to. You prepare and submit work here, but you don't run heavy jobs on it |
| **Compute node** | The machines that actually run your jobs |
| **Scheduler** | Software that decides which jobs run where and when (for example HTCondor or Slurm) |
| **Job** | A piece of work you ask the cluster to run |
| **Queue** | The waiting line of jobs |

## How using an HPC system usually works

1. **Connect** to the login node, usually with SSH.
2. **Prepare** your program and input files.
3. **Submit** a job to the scheduler, describing what you want to run and what resources you need.
4. **Wait** while the scheduler finds free machines. Your job may start right away or sit in the queue.
5. **Collect** your results when the job finishes.

## Important etiquette

The cluster is shared with other users. Please:

- Don't run heavy programs directly on the login node.
- Request only the resources you actually need.
- Test with a small job before submitting a big one.

## Next step

Learn how to connect: [Logging In with SSH](Logging-In-with-SSH)