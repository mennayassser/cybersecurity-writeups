# ARP Storm | CyberTalents

**Category:** Network Security  
**Difficulty:** Easy

## Challenge

An attacker was attempting to poison the ARP table of `11.0.0.100`. I was given a PCAP to investigate.

## Investigation

I opened the capture in Wireshark and initially filtered for the victim's ARP target IP:

```wireshark
arp.dst.proto_ipv4 == 11.0.0.100
```

Every packet matched, so the filter did not narrow the capture. I noticed many ARP packets arriving in a short time, all advertising sender IP `11.0.0.1` and sender MAC `00:0c:29:1e:1d:81`.

On inspecting the ARP headers, I found unusual opcode values, such as `110`, `99`, and `66`. Normal ARP traffic uses `1` (request) and `2` (reply), and these three values are not assigned to any ARP operation. Because these values fell in the ASCII range, I tested whether the opcodes encoded characters.

## Extraction

I used TShark to extract the opcodes in packet order and Python to convert them to characters:

```powershell
./tshark -r "capture.pcap" -T fields -e arp.opcode | py -c "import sys; print(''.join(chr(int(x)) for x in sys.stdin if x.strip()))"
```

The output was Base64:

```text
<Base64 string from the previous step>
```

I decoded it with Python:

```python
import base64
encoded = "<Base64 string from the previous step>"
print(base64.b64decode(encoded).decode())
```

## Flag

```text
flag{REDACTED}
```

## Takeaway

The key was recognizing that the unusual ARP opcodes carried encoded data. Looking past the sender IP and MAC to the other header fields is what exposed it: I extracted the opcode values, converted them to ASCII, and decoded the resulting Base64 string.
