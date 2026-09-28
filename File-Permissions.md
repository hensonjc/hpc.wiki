Every file and folder on a cluster has **permissions** that control who can read it, change it, or run it. This page explains how to read and change them.

## Seeing a file's permissions

Run `ls -l` in a folder to see permissions for everything in it:

```bash
ls -l
```

```text
-rwxr-xr-- 1 username groupname 220 Sep 28 10:00 hello.sh
```

That string of letters at the start, `-rwxr-xr--`, is what this whole page is about.

## Breaking down the permission string

The string has four parts:

```text
-  rwx  r-x  r--
1   2    3    4
```

| Part | Meaning |
|---|---|
| 1. First character | File type: `-` for a regular file, `d` for a directory |
| 2. Next 3 characters | Permissions for the **owner** (you, usually) |
| 3. Next 3 characters | Permissions for the **group** |
| 4. Last 3 characters | Permissions for **everyone else** |

Each group of three follows the same order:

```text
r  w  x
```

| Letter | Meaning | If missing |
|---|---|---|
| `r` | **read** — can view the file's contents | shown as `-` |
| `w` | **write** — can change or delete the file | shown as `-` |
| `x` | **execute** — can run the file as a program | shown as `-` |

So `rwxr-xr--` means:

- **Owner:** `rwx` — can read, write, and execute
- **Group:** `r-x` — can read and execute, but not write
- **Everyone else:** `r--` — can only read

## Changing permissions with letters

Use `chmod` (**change mode**) with a letter for who, `+` or `-`, and a letter for what.

| Who | Letter |
|---|---|
| Owner | `u` (user) |
| Group | `g` |
| Everyone else | `o` (other) |
| Everyone (owner, group, and other) | `a` (all) |

Make a file runnable by the owner (the most common one you'll use):

```bash
chmod +x hello.sh
```

Give the group write access:

```bash
chmod g+w hello.sh
```

Remove write access from everyone else:

```bash
chmod o-w hello.sh
```

Give everyone read access:

```bash
chmod a+r hello.sh
```

## Changing permissions with numbers

Each permission has a number value:

| Permission | Number |
|---|---|
| read (`r`) | 4 |
| write (`w`) | 2 |
| execute (`x`) | 1 |
| none | 0 |

**Add the numbers together** to get the permission level for one group (owner, group, or other):

| Combination | Total | Meaning |
|---|---|---|
| read + write + execute | 4+2+1 = **7** | `rwx` |
| read + write | 4+2 = **6** | `rw-` |
| read + execute | 4+1 = **5** | `r-x` |
| read only | 4 = **4** | `r--` |
| write + execute | 2+1 = **3** | `-wx` |
| write only | 2 = **2** | `-w-` |
| execute only | 1 = **1** | `--x` |
| nothing | 0 = **0** | `---` |

A full `chmod` command uses **three digits**, one for each of owner, group, other, in that order:

```text
chmod 754 hello.sh
```

This means:

- **7** (owner): read + write + execute
- **5** (group): read + execute
- **4** (other): read only

## Common permission settings

| Command | Result | When to use it |
|---|---|---|
| `chmod 755 file` | Owner: full access. Everyone else: read and run only | A script others should be able to run, but not edit |
| `chmod 644 file` | Owner: read and write. Everyone else: read only | A normal data or text file |
| `chmod 700 file` | Only the owner can do anything | A private script or file |
| `chmod 600 file` | Only the owner can read or write, nobody can run it | Sensitive files, like ones with passwords |
| `chmod +x file` | Adds run permission for the owner, without changing anything else | The quickest way to make a script runnable |

## Why this matters on HTCondor

When you submit a job, the `executable` file listed in your submit file (like `hello.sh`) needs execute permission, or HTCondor can't run it. This is exactly what `chmod +x hello.sh` does in [Your First Job](HTCondor-First-Job).

## Common problems

| Problem | What to try |
|---|---|
| **`Permission denied` when running `./hello.sh`** | Run `chmod +x hello.sh`, then try again. |
| **HTCondor job fails immediately with no output** | Check that your executable has run permission: `ls -l hello.sh` should show an `x`. |
| **I can't edit a file I own** | Check the permissions with `ls -l`. You may need `chmod u+w filename`. |
| **`Operation not permitted`** | You may not own the file, or don't have permission for what you're trying to do. Check with `ls -l` and ask for help if you're unsure. |

## Quick reference

| Number | Letters | Meaning |
|---|---|---|
| 7 | rwx | read, write, execute |
| 6 | rw- | read, write |
| 5 | r-x | read, execute |
| 4 | r-- | read only |
| 3 | -wx | write, execute |
| 2 | -w- | write only |
| 1 | --x | execute only |
| 0 | --- | no permissions |

## Next step

Head back to [Your First Job](HTCondor-First-Job) or [Basic Linux Commands](Basic-Linux-Commands).