# TryHackMe: RootMe

**Category:** Offensive Security
**Difficulty:** Easy
**Focus:** Enumeration, web exploitation via file upload, reverse shells, privilege escalation
**Status:** Completed — user and root flags recovered

## Objective

RootMe is a Linux exploitation challenge covering reconnaissance, obtaining a shell through a file upload vulnerability, and escalating to root. The room asks for both a user flag and a root flag.

## Stage 1: Reconnaissance

I started by scanning the target for open ports and identifying the services running (SSH and an Apache HTTP server). I don't have my exact initial Gobuster command or scan output saved, but the scan led me to `/panel/`, which turned out to be a file upload interface, and `/uploads/`, where uploaded files are served back.

## Stage 2: File Upload Investigation

With the upload form located, I started testing how it handled input.

**First observation:** an empty upload request was rejected — the application does at least some validation.

**Second observation:** uploading a `.php` file directly was rejected, with the server stating PHP files weren't allowed.

**Bypass:** incomplete file-extension filtering is the weakness here — the filter blocks `.php` specifically but not PHP-executable-equivalent extensions. I renamed my payload to use the `.php5` extension, which the server still happily executed as PHP, and the upload went through.

**Lesson learned:** a rejected upload tells you what the filter checks, not that the upload path is secure — understanding exactly *what* is validated (extension string matching, not actual content) is what makes the bypass obvious.

## Stage 3: Locating the Uploaded File

Uploading the payload wasn't enough by itself — I needed to find where the application stored it and confirm it would actually execute as PHP rather than just being served as a static file. I located the uploaded file under `/uploads/`.

**Lesson learned:** a successful upload doesn't automatically mean code execution. You still need to confirm where the file lands and whether the server treats it as executable.

## Stage 4: Obtaining a Reverse Shell

I started a Netcat listener on my attacking machine:

```
nc -lvnp 4444
```

Triggering the uploaded payload, the listener caught a connection. The shell identified the remote machine as Linux and returned:

```
uid=33(www-data)
gid=33(www-data)
groups=33(www-data)
```

This confirmed remote command execution as the web server account.

**Problem:** the shell displayed `/bin/sh: 0: can't access tty; job control turned off` — a limited shell without normal terminal job control. I could still run commands, just without full interactivity.

## Stage 5: Filesystem Investigation

```
pwd
```
returned `/`. Listing the filesystem:
```
ls -a
```
showed the standard top-level Linux directories (`bin`, `boot`, `dev`, `etc`, `home`, `opt`, `proc`, `root`, `tmp`, `usr`, `var`). I explored from there to orient myself, including checking `/var` since that's commonly where web content and data live on Debian-based Apache setups.

Since the user home directories themselves were empty, I searched the filesystem directly:

```
find / -type f -name user.txt 2>/dev/null
```

This returned `/var/www/user.txt`, which I read with `cat` to get the user flag.

## Stage 6: Privilege Escalation Enumeration

With initial access as `www-data` confirmed (not an admin account), I moved to looking for a path to root. The room points toward SUID-enabled executables — binaries that run with their owner's privileges regardless of who invokes them.

During enumeration I found an SSH-related executable under `/snap/core/8268/usr/lib/openssh/`, and more importantly:

```
/usr/bin/python2.7
```

with the SUID bit set. A full language interpreter running with inherited root privileges is a serious misconfiguration — a SUID Python binary can be used to spawn a shell that retains the owner's (root's) effective privileges.

I exploited this with:

```
python2.7 -c 'import os; os.execl("/bin/sh", "sh", "-p")'
```

The `-p` flag preserves the effective user ID, so the spawned shell kept root's privileges. `whoami` confirmed `root`, and reading `/root/root.txt` gave the root flag.

## Overall Learning

- **Reconnaissance:** service discovery, web directory enumeration, identifying promising attack surfaces.
- **Web exploitation:** testing upload restrictions, understanding what a filter actually checks vs. what it's trying to prevent.
- **Initial access:** setting up a Netcat listener, establishing a reverse shell, working within the limits of a non-interactive shell.
- **Privilege escalation:** enumerating SUID binaries, and exploiting a misconfigured SUID Python interpreter to spawn a root shell.
