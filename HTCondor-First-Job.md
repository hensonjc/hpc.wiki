# Running Your First HTCondor Job

HTCondor is a job scheduling system used to run computing jobs across a pool of shared machines. This tutorial walks through submitting a basic job from start to finish.

## Prerequisites

- You should already have an account and be able to log in to the submit node via SSH. See [Logging In with SSH](Logging-In-with-SSH) if you need help.
- No prior HTCondor experience needed.

## Step 1: Write the program to run

Create a file called `hello.sh`:

```bash
#!/bin/bash
echo "Hello from HTCondor!"
hostname
date
```

Make it executable:

```bash
chmod +x hello.sh
```

## Step 2: Write the submit file

The submit file tells HTCondor what to run and what resources it needs. Create a file called `hello.sub`:

```text
executable      = hello.sh
output          = hello.out
error           = hello.err
log             = hello.log

request_cpus    = 1
request_memory  = 1GB
request_disk    = 1GB

queue
```

## Step 3: Submit the job

```bash
condor_submit hello.sub
```

HTCondor will reply with something like:

```text
1 job(s) submitted to cluster 123.
```

That number is your cluster ID. You can use it to check on your job.

## Step 4: Check the job status

```bash
condor_q
```

The `ST` column shows the status: `I` means idle (waiting) and `R` means running. If your job already finished, it won't show up here. That's normal.

## Step 5: View the output

Once the job is done, look at the output file:

```bash
cat hello.out
```

You should see something like:

```text
Hello from HTCondor!
node042.cluster.edu
Mon Sep 28 10:00:05 ChST 2026
```

The hostname will be the compute node your job ran on. If something went wrong, check `hello.err` and `hello.log` for details.

## Common issues

- **Job stays idle for a long time:** the pool may be busy, or you may be requesting more resources than are available.
- **`hello.out` is empty or missing:** check `hello.err` and `hello.log` for the actual error.
- **"Permission denied":** make sure you ran `chmod +x hello.sh` before submitting.
- **`condor_submit: command not found`:** you may not be on the submit node. Check that you're logged in to the right machine.

## Next step

Learn how to ask for more CPUs, memory, or GPUs: [Requesting Resources](HTCondor-Requesting-Resources)