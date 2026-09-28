HTCondor is a system that runs your programs on a pool of shared computers. In this tutorial you'll create a tiny program, tell HTCondor to run it, and look at the results. No experience needed. Just follow each step in order.

## Before you start

- You need to be logged in to the cluster. If you aren't sure how, see [Logging In with SSH](Logging-In-with-SSH).
- Everything below is typed into the **terminal** window where you're logged in to the cluster.

## How to copy and paste into the terminal

You'll be copying commands from this page and pasting them into your terminal.

- **Copy:** hover over a gray code box on this page and click the copy icon in the top-right corner.
- **Paste into the terminal:**
  - **Windows (PowerShell or Windows Terminal):** right-click in the terminal window, or press `Ctrl+V`
  - **Mac Terminal:** press `Cmd+V`
  - **Linux:** press `Ctrl+Shift+V`
- After pasting a command, press **Enter** to run it.

## What is scratch space?

Your **home directory** is where you land when you log in. It's usually small. **Scratch space** is a large, fast storage area meant for running jobs and holding data while you work on it.

- Run your jobs from scratch, not from your home directory.
- Scratch is for **temporary** files. It is usually **not backed up**, and old files may be deleted automatically after a period of time.
- Copy anything important to a safe place when you're done.

## Step 1: Go to your scratch space

Type this and press Enter:

```bash
cd /scratch/$USER
```

`$USER` is a shortcut that the system replaces with your own username, so you can paste this command exactly as written.

To confirm you're in the right place, type:

```bash
pwd
```

You should see something like this (with your own username):

```text
/scratch/username
```

If you get an error like `No such file or directory`, ask your instructor for the correct scratch path.

## Step 2: Make a folder for this tutorial

It's tidy to keep each project in its own folder. Copy and paste this, then press Enter:

```bash
mkdir first_job
```

Now move into that folder:

```bash
cd first_job
```

Check where you are:

```bash
pwd
```

You should see a path that ends with `first_job`:

```text
/scratch/username/first_job
```

## Step 3: Create the program with nano

We'll write a very small program that prints a message, the name of the computer it runs on, and the date.

**nano** is a simple text editor that works inside the terminal. To create a new file called `hello.sh`, type:

```bash
nano hello.sh
```

The screen will change to a blank editor. You'll see a list of shortcuts at the bottom. The `^` symbol means the **Ctrl** key, so `^X` means `Ctrl+X`.

Now copy and paste this text into the editor:

```bash
#!/bin/bash
echo "Hello from $(hostname)"
echo "Started at $(date)"
sleep 10
echo "Done."
```

**Don't press Enter after pasting** unless you need a new line.

### How to save and exit nano

1. Press **Ctrl+O** (the letter O, not zero). This means "save" (nano calls it "Write Out").
2. At the bottom, nano asks `File Name to Write: hello.sh`. Just press **Enter** to confirm.
3. Press **Ctrl+X** to exit nano and go back to the terminal.

You're back at the normal prompt. To check the file was saved, type:

```bash
cat hello.sh
```

`cat` prints the contents of a file. You should see the four lines you pasted.

### Make the program runnable

Computers need to be told a file is allowed to run as a program. Type:

```bash
chmod +x hello.sh
```

Nothing will be printed. That's normal. It means it worked.

### Test it (optional)

You can run the program yourself to make sure it works before giving it to HTCondor:

```bash
./hello.sh
```

You should see something like:

```text
Hello from EPSCoRServer
Mon Sep 28 10:00:05 UTC 2026
```

## Step 4: Create the submit file

HTCondor needs a second file, called a **submit file**, that tells it what to run and how much computer power to give it.

Open a new file in nano:

```bash
nano hello.sub
```

Copy and paste this into the editor:

```text
executable      = hello.sh
output          = hello.out
error           = hello.err
log             = hello.log

request_cpus    = 1
request_memory  = 128MB
request_disk    = 1MB

queue
```

Save and exit the same way as before:

1. Press **Ctrl+O**
2. Press **Enter**
3. Press **Ctrl+X**

### What do these lines mean?

| Line | Meaning |
|---|---|
| `executable` | The program to run (our `hello.sh`) |
| `output` | File where the program's normal output will be saved |
| `error` | File where any error messages will be saved |
| `log` | File where HTCondor records what happened to your job |
| `request_cpus` | How many CPU cores you need |
| `request_memory` | How much memory (RAM) you need |
| `request_disk` | How much disk space you need |
| `queue` | "Start the job now" |

## Step 5: Check your files

Type:

```bash
ls
```

`ls` lists the files in the current folder. You should see:

```text
hello.sh  hello.sub
```

If either is missing, go back to the step where you created it.

## Step 6: Submit the job

Make sure you're still in your scratch folder (`pwd` should show a path ending in `first_job`). Then submit:

```bash
condor_submit hello.sub
```

You should see something like:

```text
Submitting job(s).
1 job(s) submitted to cluster 2004.
```

The number (2004 here) is your **cluster ID**. Yours will be different.

## Step 7: Check on your job

```bash
condor_q
```

This shows your jobs in the queue. Look at the `ST` column:

- `I` means **idle**: waiting for a free computer
- `R` means **running**
- If you see no jobs listed, your job has probably already **finished**. That's fine.

You can run `condor_q` again every few seconds to watch the status change.

## Step 8: Look at the results

Once your job is done, new files will appear in your folder. Check with:

```bash
ls
```

You should now see:

```text
hello.err  hello.log  hello.out  hello.sh  hello.sub
```

Print the output file: use command (cat) short for concatenate

```bash
cat hello.out
```

You should see something like this:

```text
Hello from citadel3
Started at Mon Sep 28 12:13:59 ChST 2026
Done.
```

Notice the second line is a different computer name than when you tested it yourself. That's because HTCondor ran your job on a **compute node**, not the login node. **You just ran your first job on a cluster!**

## If something went wrong

Look at the error and log files:

```bash
cat hello.err
```

```bash
cat hello.log
```

## Coming back later

If you log out and return another day, your files are still in scratch (until they're cleaned up). To get back to your folder:

```bash
cd /scratch/$USER/first_job
```

## Common problems

| Problem | What to try |
|---|---|
| **`No such file or directory` when going to scratch** | The scratch path may be different on this cluster. Ask your instructor. |
| **`nano: command not found`** | Ask your instructor. You may need to use a different editor such as `vi`. |
| **I pasted text and it looks messy in nano** | Press **Ctrl+X**, then press **N** if it asks to save, and start again with `nano hello.sh`. |
| **`Permission denied` when running `./hello.sh`** | You skipped `chmod +x hello.sh`. Run that command and try again. |
| **`condor_submit: command not found`** | You may not be on the right machine. Make sure you're logged in to the cluster's login/submit node. |
| **`condor_q` shows the job as `I` for a long time** | The cluster may be busy. Wait a few minutes. If it stays idle for a long time, ask your instructor. |
| **`hello.out` is empty or missing** | The job may not have finished yet. Wait a bit and check `condor_q`, then look at `hello.err` and `hello.log`. |
| **I made a typo in a file** | Open it again with `nano hello.sh` (or `nano hello.sub`), fix it, then save with Ctrl+O, Enter, Ctrl+X. |

## Quick reference: nano

| To do this | Press |
|---|---|
| Save the file | `Ctrl+O`, then `Enter` |
| Exit nano | `Ctrl+X` |
| Cancel and exit without saving | `Ctrl+X`, then `N` |
| Move around | Arrow keys |

## Next step

Learn how to ask for more CPUs, memory, or GPUs: [Requesting Resources](HTCondor-Requesting-Resources)