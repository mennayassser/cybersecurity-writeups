# CyberDefenders — RedLine (Memory Forensics)

**Category:** Digital Forensics & Incident Response (DFIR) — Memory Forensics
**Tool:** Volatility 3
**Environment:** Kali Linux (VirtualBox VM)
**Result:** 7/7 solved

**Why this lab:** Recommended by my mentor as a first DFIR lab — labeled "easy" on CyberDefenders, so I picked it as an entry point into memory forensics.

## Scenario

A Windows memory image (`MemoryDump.mem`) was provided for analysis, with the working theory that the host was compromised and possibly used as a pivot point (VPN tunnel) alongside a malware infection.

## Setup

Ran entirely inside a Kali VM rather than the host Windows machine — memory dumps can carry live malware artifacts, so I kept the analysis isolated rather than doing it on the host.

Installed Volatility 3 via the official GitHub clone rather than pip, to get the current dev branch:

```bash
pip install volatility3 --break-system-packages
```

First run against the dump automatically pulled the correct kernel symbol pack:

```bash
vol -f MemoryDump.mem windows.info
```

Confirmed the image was a Windows 10 system, single point-in-time snapshot, before doing any further analysis — this is the step that validates the dump is intact and readable before trusting anything else Volatility reports.

## Methodology

**1. Baseline the process tree.**
Ran `windows.pslist` and `windows.pstree` to get the full process list and parent-child structure. Piped large outputs to a file and opened them in Mousepad rather than reading raw scrollback in the terminal — the VM would intermittently freeze trying to render very long `pstree` output live in-terminal.

Went through the list checking each process against a mental checklist:
- Is it in the expected path (`System32` for core Windows processes)?
- Does its parent match what it should be (e.g. `lsass.exe` should trace back to `wininit.exe`, `svchost.exe` instances should trace back to `services.exe`)?
- Is the name a plausible typosquat of something legitimate?

Most of the list checked out as expected Windows infrastructure (`csrss.exe`, `wininit.exe`, `services.exe`, `lsass.exe`, `spoolsv.exe`, `RuntimeBroker.exe`, `SearchIndexer.exe`, `TiWorker.exe` — the latter tied to the Windows servicing stack under `WinSxS`, a legitimate path despite the long hashed folder name).

**2. Isolate the suspicious process.**
Found the actual anomaly:

```
5896   8844   oneetx.exe   ...   \Device\HarddiskVolume3\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe
```

Two immediate red flags: an unrecognized process name, and a path — running out of a randomly-named subfolder inside `AppData\Local\Temp` — that's a classic dropper/loader pattern. Legitimate software very rarely executes its main binary directly from a Temp subfolder like this.

This became the anchor process for the rest of the investigation — PID 5896.

**3. Spot the child process spawned by `oneetx.exe`.**
Still in the same `pslist`/`pstree` output from step 1, found a second process hanging directly off `oneetx.exe`:

```
7732   5896   rundll32.exe   ...
```

`rundll32.exe` is a legitimate Windows binary (used to run functions exported from a DLL), but it's also a well-known living-off-the-land technique — malware frequently invokes it to execute malicious code while looking like normal system activity. Seeing it spawned directly by an already-suspicious Temp-folder process, rather than by a typical parent like `explorer.exe` or `services.exe`, reinforced that `oneetx.exe` was actively doing something beyond just sitting in memory — it was launching further execution.

**4. Check memory protection on the suspicious process.**
Ran `windows.malfind` against PID 5896 to check for injected/suspicious memory regions and their protection flags — the question asked specifically what protection was applied to the flagged region (e.g. `PAGE_EXECUTE_READWRITE`, the classic injection indicator where a region is simultaneously writable and executable, which legitimate code rarely needs).

```bash
vol -f MemoryDump.mem windows.malfind --pid 5896
```

**5. Confirm network activity tied to the suspicious process.**
Ran `windows.netscan` and filtered for PID 5896:

```bash
vol -f MemoryDump.mem windows.netscan | grep 5896
```

Found an outbound connection from PID 5896 to `77.91.124.20` on port 80 (plain HTTP), confirming this process was actively communicating externally — consistent with C2 (command-and-control) traffic. **`77.91.124.20` was the attacker's IP.**

**6. Identify the VPN process (separate thread of investigation).**
One of the lab questions asked about a process responsible for a VPN connection. Went through the full `netscan` output looking for public-IP connections tied to processes I hadn't yet accounted for. Initially assumed this had to be a recognizable VPN client name and spent time checking for common vendor names (OpenVPN, WireGuard, etc.) — none of those appeared, because this is a fabricated lab dataset, not real-world software.

Went back to `pslist` and traced parent-child relationships around the unaccounted-for PIDs instead. Found `tun2socks.exe` (a real tunneling helper binary) running as a child of `Outline.exe` — Outline is an actual VPN application. The lab's expected answer was the parent application (`Outline.exe`), not the tunneling helper — a good reminder to check the full ancestry of a process, not just the one directly holding the network connection.

**7. Extract the C2 URL.**
`windows.cmdline` against PID 5896 returned nothing useful (empty args) — the process's launch command wasn't captured in a way Volatility's cmdline plugin could recover. Fell back to a raw string search across the whole memory image, filtered for the file extension I was looking for:

```bash
strings MemoryDump.mem | grep -i "\.php"
```

This surfaced the full C2 URL directly: `http://77.91.124.20/store/games/index.php` — confirming both the attacker's IP and the specific PHP endpoint the malware was checking in with.

**8. Final path conversion.**
For the "full path of the malicious executable" question, converted Volatility's raw device-path notation to the standard Windows drive-letter format for the answer:

```
\Device\HarddiskVolume3\...  →  C:\...
```

## Key takeaways

- `pslist`/`pstree` path-and-parent triage is the fast first pass; it caught the actual malicious process (`oneetx.exe`) almost immediately once I stopped skimming and checked every unfamiliar name against its path and parent.
- Not every plugin returns data — `cmdline` was empty for the process that mattered most here, and the fallback (raw `strings` search on the image) was what actually produced the answer. Worth trying immediately rather than assuming a dead end.
- "Process responsible for X" questions aren't always the process directly holding the resource (the network socket, in this case) — sometimes it's the parent application, and tracing the full ancestry chain matters.
- Large plugin output rendered live in-terminal was enough to freeze the VM more than once; piping straight to a file became a standing habit for the rest of the lab.
