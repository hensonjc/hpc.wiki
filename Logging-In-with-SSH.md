
SSH (Secure Shell) is how you connect to an HPC cluster from your own computer. It gives you a command-line window on the cluster's login node.

## What you need

- Your cluster **username** and **password**
- The cluster's **hostname**: tarakitu.uog.edu
- A connection to the required network. Some clusters need a campus VPN when you're off campus.

In the examples below, replace `username` and `login.cluster.edu` with your own details.

## Step 1: Open a terminal

- **Windows 10/11:** open **Windows command prompt** or **PowerShell** from the Start menu.
- **Mac:** open **Terminal** (search for it with Spotlight).
- **Linux:** open your terminal application.

## Step 2: Connect

Type this command and press Enter: 
Replace username with your assigned username.

```bash
ssh username@tarakitu.uog.edu
```

## Step 3: Accept the host key (first time only)

The first time you connect, you'll see a message like this:

```text
The authenticity of host 'tarakitu.uog.edu' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press Enter. You won't be asked again for this cluster.

```
╰─ ssh username@tarakitu.uog.edu                                                                                                                                                          ─╯
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html

 Guam NSF
  ______ _____   _____  _____      _____  
 |  ____|  __ \ / ____|/ ____|    |  __ \ 
 | |__  | |__) | (___ | |     ___ | |__) |
 |  __| |  ___/ \___ \| |    / _ \|  _  / 
 | |____| |     ____) | |___| (_) | | \ \ 
 |______|_|    |_____/ \_____\___/|_|  \_\
                                          
 *******************************************

  National Science Foundation - OIA-1946352

 *******************************************

 Please acknowledge NSF in your publications 
 if you use this cluster for data analysis.

 Si Yu'os Ma'åse!

username@tarakitu.uog.edu's password:
```

## Step 4: Enter your password

Type your password and press Enter.

**Note:** nothing will appear on screen while you type your password, not even dots. This is normal. Just type it and press Enter.

**If this is your first time, type in your temp pass provided to you first. Then after, you will be prompted to create a new password.

## Step 5: You're in

You should now see a prompt like this:

```text
[username@login01 ~]$
```

You are now on the cluster's login node. Try a command to check:

```bash
hostname
```
You should see it return: $${\color{lightgreen}EPSCorServer}$$


## Logging out

When you're done, type:

```bash
exit
```

## Common issues

- **"Connection timed out":** check the hostname for typos, and check whether you need to be on the campus network or VPN.
- **"Permission denied":** check your username and password. Usernames are case-sensitive.
- **"Could not resolve hostname":** there is probably a typo in the hostname, or you have no internet connection.

## Next step

Learn the commands you'll use on the cluster: [Basic Linux Commands](Basic-Linux-Commands)