# Basic Linux Commands

When you log in to the cluster, you're using a text-only interface called the **command line**. Instead of clicking icons, you type commands. This page covers the handful you'll use constantly.

## How to practice

Follow along by typing (or copying and pasting) each command into your terminal after logging in. See [Logging In with SSH](Logging-In-with-SSH) if you're not connected yet.

## Where am I? — `pwd`

`pwd` means **print working directory**. It shows the folder you're currently in.

```bash
pwd
```

```text
/home/username
```

## What's in this folder? — `ls`

`ls` **lists** the files and folders in your current location.

```bash
ls
```

Add `-l` for a detailed list (sizes, dates, permissions):

```bash
ls -l
```

Add `-a` to also show hidden files (ones starting with a dot):

```bash
ls -a
```

You can combine flags: `ls -la`.

## Moving around — `cd`

`cd` means **change directory**. This is how you move between folders.

```bash
cd first_job
```

Move up one level (to the parent folder):

```bash
cd ..
```

Jump straight back to your home directory from anywhere:

```bash
cd
```

## Making a folder — `mkdir`

`mkdir` **makes a directory** (a folder).

```bash
mkdir practice
```

## Creating and viewing files

### Creating or editing a file with nano

**nano** is a simple text editor that works inside the terminal. To create or open a file:

```bash
nano notes.txt
```

The screen changes to a blank (or existing) editor, with a list of shortcuts along the bottom. The `^` symbol means the **Ctrl** key, so `^X` means `Ctrl+X`. 

Type or paste your text, then save and exit like this:

1. Press **Ctrl+O** (the letter O, not zero). This means "save" (nano calls it "Write Out").
2. nano asks `File Name to Write: notes.txt` at the bottom. Press **Enter** to confirm the name.
3. Press **Ctrl+X** to exit nano and return to the terminal.

**Remember:** while you're inside nano, pasting only adds text to the file. Pressing Enter just makes a new line. Nothing runs until you're back at the normal terminal prompt.

## Key presses by operating system

| Action | Windows | Mac | Linux |
|---|---|---|---|
| Paste into terminal | `Ctrl+V` (or right-click) | `Cmd+V` (⌘V) | `Ctrl+Shift+V` |
| Save in nano | `Ctrl+O` | `Control+O` | `Ctrl+O` |
| Confirm filename in nano | `Enter` | `Enter` | `Enter` |
| Exit nano | `Ctrl+X` | `Control+X` | `Ctrl+X` |
| Cancel without saving in nano | `Ctrl+X`, then `N` | `Control+X`, then `N` | `Ctrl+X`, then `N` |

**Note for Mac users:** pasting uses **Command (⌘)**, but nano runs on the remote Linux server, so its shortcuts always use **Control**, not Command. Keep an eye on which one you're using.

### Viewing a file with cat

`cat` prints a file's entire contents to the screen at once. Good for short files:

```bash
cat notes.txt
```

### Viewing a file with less

For a longer file, `less` lets you scroll through it a page at a time instead of dumping it all at once:

```bash
less notes.txt
```

Use the arrow keys or Page Up/Page Down to scroll, and press `q` to quit and return to the terminal.

## Copying, moving, and renaming

Copy a file (`cp`, meaning **copy**):

```bash
cp notes.txt notes_backup.txt
```

Move or rename a file (`mv`, meaning **move**). Renaming is just "moving" a file to a new name in the same folder:

```bash
mv notes.txt final_notes.txt
```

## Deleting files and folders

**Be careful with these. There is no "recycle bin" on the command line. Once deleted, files are usually gone for good.**

Delete a file:

```bash
rm notes.txt
```

Delete an empty folder:

```bash
rmdir practice
```

Delete a folder and everything inside it:

```bash
rm -r practice
```

## Permissions — `chmod`

Every file has permissions controlling who can read, write, or run it. You'll mainly use this to make a script runnable:

```bash
chmod +x hello.sh
```

For a full explanation of read, write, and execute permissions, including the number system (like `755`), see [File Permissions](File-Permissions).

## Checking storage space

On a cluster, storage is often limited and shared. These commands help you keep track:

Check how much space a folder is using:

```bash
du -sh foldername
```

Check your overall storage quota (if your cluster provides this):

```bash
quota -s
```

## Seeing what you've typed before

Press the **up arrow** to bring back your last command, and press it again to go further back. This saves a lot of retyping.

You can also search your command history:

```bash
history
```

## Clearing the screen

If your terminal gets cluttered, clear it:

```bash
clear
```

This only clears the display. It doesn't delete anything or stop any running jobs.

## Quick reference

| Command | What it does |
|---|---|
| `pwd` | Show current folder |
| `ls` | List files in current folder |
| `ls -la` | List all files, with details |
| `cd foldername` | Move into a folder |
| `cd ..` | Move up one level |
| `cd` | Go to home directory |
| `mkdir name` | Create a folder |
| `cat file` | Print a file's contents |
| `less file` | Scroll through a file (`q` to quit) |
| `cp source dest` | Copy a file |
| `mv source dest` | Move or rename a file |
| `rm file` | Delete a file |
| `rm -r folder` | Delete a folder and its contents |
| `chmod +x file` | Make a file runnable |
| `du -sh folder` | Show folder size |
| `history` | Show past commands |
| `clear` | Clear the screen |

## Common problems

| Problem | What to try |
|---|---|
| **`No such file or directory`** | Check for typos, and confirm you're in the right folder with `pwd` and `ls`. |
| **`Permission denied`** | You may need `chmod +x` on the file, or you don't have access to that folder. |
| **`rm: cannot remove ... Is a directory`** | Use `rm -r` instead of `rm` for folders. |
| **I deleted the wrong file** | There usually isn't an undo. Check with your instructor if it was important; some clusters keep backups. |
| **Command not found** | Check for typos. Commands are case-sensitive: `LS` is not the same as `ls`. |

## Next step

Ready to run something on the cluster? Head to [Your First Job](HTCondor-First-Job).