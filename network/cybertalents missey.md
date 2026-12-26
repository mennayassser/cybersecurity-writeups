# Missey | CyberTalents

**Category:** Network Security  
**Difficulty:** Easy

## Challenge

> Seems someone tried to bruteforce on IPs, so can you reveal what he hides?

I analyzed the provided `Missey.pcap` in Wireshark.

## Investigation

I noticed a large number of TCP SYN packets from `192.168.1.7` to different `192.126.117.x` addresses, generally targeting port `80`. The suspicious packets were 56 bytes long and contained **2 bytes of TCP payload**. I also saw separate TLS traffic involving `162.159.133.234`, which was not part of the SYN sequence I wanted to reconstruct.

I initially filtered on the sender:

```wireshark
ip.src == 192.168.1.7 && tcp
```

Inspecting a SYN packet's payload showed hex `35 61`, or ASCII `5a`. Other packets had different two-character payloads, suggesting that the traffic carried an encoded message.

## Extraction and decoding

I used TShark to extract the two-byte payloads in capture order, then Python to convert the payload bytes to ASCII and decode the resulting hexadecimal text:

```powershell
./tshark -r "Missey.pcap" -Y "ip.src == 192.168.1.7 && tcp.flags.syn == 1 && tcp.len == 2" -T fields -e tcp.payload | py -c "import sys; data = ''.join(bytes.fromhex(x.strip().replace(':', '')).decode('ascii') for x in sys.stdin if x.strip()); print(bytes.fromhex(data).decode('utf-8', errors='replace'))"
```

The output contained `FLAG{REDACTED}`, but the challenge rejected it. Looking back at the capture, I realized some SYN packets were marked **TCP Retransmission**. Including their payloads had added a duplicate character.

I corrected the extraction by excluding retransmissions:

```powershell
./tshark -r "Missey.pcap" -Y "ip.src == 192.168.1.7 && tcp.flags.syn == 1 && tcp.len == 2 && !tcp.analysis.retransmission" -T fields -e tcp.payload | py -c "import sys; data = ''.join(bytes.fromhex(x.strip().replace(':', '')).decode('ascii') for x in sys.stdin if x.strip()); print(bytes.fromhex(data).decode('utf-8', errors='replace'))"
```

## Flag

```text
FLAG{REDACTED}
```

## Takeaway

The SYN packets concealed a message through their two-byte payloads. Extracting and decoding them was only part of the task: **retransmissions had to be excluded** to avoid duplicating data and corrupting the flag.
