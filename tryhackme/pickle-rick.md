# TryHackMe: Pickle Rick

**Category:** Web Exploitation, Linux, Privilege Escalation
**Difficulty:** Easy
**Focus:** Source/metadata reconnaissance, web enumeration, command restriction bypass, sudo misconfiguration
**Status:** Completed, 3/3 ingredients

## Objective

Pickle Rick requires exploiting a vulnerable web application to gain shell access as the web server user, then escalating to root to recover three hidden ingredients.

## Stage 1: Reconnaissance

I ran an Nmap scan against the target:

```
nmap -sV TARGET_IP
```

This identified two open ports:

- 22: SSH
- 80: HTTP

With HTTP open, I moved to investigating the web application directly.

## Stage 2: Source and Metadata Reconnaissance

Inspecting the homepage's HTML source, I found a username left in an HTML comment: `[REDACTED]`.

Checking `robots.txt` separately surfaced a second string: `[REDACTED]`. On its own it looked like a meaningless Rick-and-Morty quote, but given it turned up in the same reconnaissance pass as a username, I kept it as a likely password candidate rather than discarding it.

**Lesson learned:** credentials split across two low-effort recon sources (an HTML comment, a `robots.txt` entry) are still a full credential pair once combined — don't evaluate each find in isolation.

## Stage 3: Web Enumeration

I ran Gobuster against the target:

```
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

This surfaced `/index`, `/robots.txt`, and `/assets` (jQuery/Bootstrap assets, no obvious entry point). To go beyond static directory names, I re-ran the scan with a PHP extension:

```
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt -x php
```

This is what surfaced `login.php` — the page the username/password pair from Stage 2 was actually for.

## Stage 4: Authentication and Initial Access

I logged into `login.php` with the username from the HTML comment and the password from `robots.txt`. This succeeded and redirected me to `portal.php`. Other tabs on the portal returned access-denied, but a command execution panel was usable.

## Stage 5: Command Execution and First Ingredient

Running `ls` through the panel returned:

```
Sup3rS3cretPickl3Ingred.txt
assets
clue.txt
denied.php
index.html
login.php
portal.php
robots.txt
```

`Sup3rS3cretPickl3Ingred.txt` stood out immediately.

**Problem:** `cat` was disabled on the target. Instead of giving up on the file, I tried `less`, which worked and returned `[REDACTED]` (first ingredient).

**Lesson learned:** restricting one utility doesn't restrict the underlying read — if a tool is blocked, look for another command that performs the same primitive operation.

## Stage 6: Filesystem Enumeration and Second Ingredient

`whoami` confirmed I was running as `www-data` — the web server account, not an interactive user.

Following the hint in `clue.txt` ("look around the file system"), I checked `/home` and found `rick` and `ubuntu`. Rick's home directory contained a file named `second ingredients`.

**Problem:** the filename contains a space. I resolved this with quoting (`less "second ingredients"`) or escaping (`less second\ ingredients`).

**Problem:** the command panel doesn't persist a shell session, so `cd` had no lasting effect between submissions. I resolved this by using the absolute path directly:

```
less "/home/rick/second ingredients"
```

This returned `[REDACTED]` (second ingredient).

**Lesson learned:** a non-interactive, per-request command execution interface means absolute paths are more reliable than relative navigation.

## Stage 7: Privilege Escalation and Third Ingredient

`ls /root` returned nothing as `www-data`. Rather than assume it was a dead end, I checked the account's sudo rights:

```
sudo -l
```

Output:

```
User www-data may run the following commands:
(ALL) NOPASSWD: ALL
```

This is a critical misconfiguration — passwordless, unrestricted sudo for the web server account. Using it:

```
sudo ls /root
sudo less /root/3rd.txt
```

I recovered the third ingredient (`[REDACTED]`).

## Overall Learning

- Sensitive strings in client-visible locations (HTML comments, `robots.txt`) are full reconnaissance value once correlated, not isolated curiosities.
- Command-level restrictions (disabling `cat`) don't close off the underlying capability if alternative utilities exist.
- Non-persistent command execution interfaces require absolute-path discipline.
- Excessive sudo privileges on a low-privilege service account is a direct, trivial path to root — this is the room's real takeaway, more than any individual command.

*Note: ingredient values are redacted since they are this room's literal submitted answers.*
