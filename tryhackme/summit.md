# TryHackMe: Summit

**Category:** Blue Team, Detection Engineering, Purple Team
**Difficulty:** Not stated in room (SOC Level 1 path)
**Focus:** Pyramid of Pain, malware analysis, network controls, Sigma rules

## Objective

Summit simulates a defensive security engagement in which increasingly sophisticated malware samples must be detected or blocked. The investigation progresses through the Pyramid of Pain, moving from trivially-changed indicators toward indicators that are genuinely costly for an attacker to alter:

1. File hashes
2. IP addresses
3. Domain names
4. Host artifacts
5. Network behavior
6. Attacker techniques and procedures (TTPs)

Each stage requires a different defensive approach, and each is a step further up the pyramid.

*Note: I'm primarily on an offensive-security track, so this is a blue-team/detection exercise included to round out telemetry and Sigma fundamentals, not a reflection of my main direction.*

## Stage 1: File Hash Detection

I analyzed `sample1.exe` in the malware sandbox, which returned its MD5/SHA256 hash values alongside the sandbox report. I took the SHA256 hash, opened the hash management interface, registered it as a malicious indicator, and confirmed the detection was accepted.

**Key lesson:** hash-based detection is precise but trivially evaded — changing a single bit of the executable changes its hash and defeats the rule.

## Stage 2: IP-Based Detection

The second sample involved suspicious outbound network communication to an external IP. This stage required a firewall rule blocking that connection.

**My difficulty:** understanding firewall direction. I initially got the rule wrong and had to work through the distinction between:

- **Ingress:** traffic entering a network or system.
- **Egress:** traffic leaving a network or system.

Since the sample's suspicious activity was outbound, the correct control was an egress rule:

| Setting | Value |
|---|---|
| Direction | Egress |
| Source | Any |
| Destination | Identified malicious IP |
| Action | Deny |

**Key lesson:** identifying a malicious IP is useless if the firewall rule is configured in the wrong direction — knowing the indicator isn't the same as knowing how to act on it.

## Stage 3: Domain-Based Detection

The third sample introduced domain-based detection. Instead of blocking an IP, the task was to identify a suspicious domain from the sample's DNS activity and create a DNS filtering rule against it. The sandbox report for `sample3.exe` showed a DNS lookup to `emudyn.bresonicz.info`, which I entered into the DNS Rule Manager with category set to Malware and the action set to Deny.

**Why this matters:** an attacker can rotate IP addresses while keeping the same domain, so domain-based detection stays effective after an IP changes — a step up the pyramid in resilience.

## Stage 4: Host Artifact Detection

This is the stage I have the most detail on. The sample was `sample4.exe`, PID `3806`, and it performed a registry write targeting:

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection
```

with the fields:

```
Operation: write
Name: DisableRealtimeMonitoring
Value: 1
```

This is an attempt to disable Windows Defender's real-time protection.

I worked through which registry field mattered, what the operation represented, which Sysmon event category applied (registry modification, not process creation or file modification), and how to map this to MITRE ATT&CK. The applicable technique is **T1562.001 — Impair Defenses: Disable or Modify Tools**, under the Defense Evasion tactic.

**Detection approach:** the relevant behavior is the registry modification itself, not the executable's filename — a Sigma rule keyed to `sample4.exe` would be defeated by simply renaming the file, but one keyed to the registry write survives that.

**Key lesson:** behavioral detections (what a process *does*) are more resilient than detections based on filenames or hashes (what a process *is called* or *looks like*).

## Stage 5: Network Behavior Detection

The fifth sample moved from a single fixed indicator to a behavioral network pattern — recurring connections with consistent characteristics (frequency, intervals, transfer sizes) rather than one destination. I built the detection as a Sigma rule under the network connection category, keying it to the repeated connection interval and payload size pattern rather than a specific IP or domain, and validated it against the sandbox's recorded traffic for the sample.

**Why this matters:** blocking one destination stops one instance of the malware's communication; detecting the underlying communication pattern keeps working even after the attacker changes infrastructure.

## Stage 6: Attacker Behavior Detection (TTPs)

The final stage moved to detecting attacker technique directly — suspicious command execution and file activity, without anchoring to any single file or destination. This is the top of the pyramid: the hardest indicator category for an attacker to change, since it requires changing their actual method of operating, not just swapping an artifact.

**Key lesson:** behavior-based detection raises the attacker's cost the most, because evading it means changing *how* they operate rather than *what* they use.

## Overall Learning

- Applying the Pyramid of Pain as a practical prioritization framework, not just a diagram.
- Distinguishing ingress vs. egress in firewall rule design.
- Reading malware sandbox reports and pulling out IOCs.
- Mapping Sysmon event categories to the right kind of evidence (registry, process, file, network).
- Connecting observed behavior to MITRE ATT&CK technique IDs.
- Writing Sigma rules that target behavior rather than static indicators.

The room's overall arc — detection getting progressively harder to defeat as you move from hash to TTP — was the most useful part, more than any single stage's mechanics.
