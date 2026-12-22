# TryHackMe: Confidential

**Category:** Digital Forensics
**Difficulty:** Easy
**Tools:** Poppler (`pdfimages`), Linux terminal, phone QR scanner
**Status:** Completed

## Objective

Recover a secret flag hidden inside a QR code embedded in a confidential PDF, where the QR code was partially obscured by an image placed on top of it, preventing a direct scan.

## Stage 1: Initial Investigation

I navigated to the provided directory:

```
/home/ubuntu/confidential
```

which contained `Repdf.pdf`. I opened it first in the graphical PDF viewer rather than the terminal.

**Visual observation:** the red triangle covering the QR code looked noticeably different from the rest of the document — more vivid colors, sharper edges. That mismatch suggested the triangle was a separate image layered on top rather than something permanently merged into the page, and that the original QR code might still exist underneath it. I decided to inspect the PDF's internal structure to test that.

## Stage 2: Inspecting Embedded Images

I used `pdfimages`, part of the Poppler toolkit, to list the image objects inside the document:

```
pdfimages -list Repdf.pdf
```

Output:

```
page num type   width height color comp bpc
------------------------------------------------
1    0   image  850   1100   gray   1    8
1    1   image  187   169    rgb    3    8
1    2   smask  187   169    gray   1    8
```

| Object | Dimensions | Type |
|---|---|---|
| Image 0 | 850 × 1100 | Grayscale |
| Image 1 | 187 × 169 | RGB |
| Image 2 | 187 × 169 | Soft mask |

This confirmed the hypothesis: the PDF holds separate image resources rather than one flattened image. The large grayscale image is the document's main content; the smaller RGB image and its soft mask match the dimensions of the overlay sitting on top of the QR code.

## Stage 3: Extracting the Embedded Images

```
pdfimages -png Repdf.pdf extracted
```

- `pdfimages` extracts embedded images from a PDF.
- `-png` saves them as PNG.
- `extracted` is the output filename prefix.

Opening `extracted-000.png` showed the QR code with the red triangle gone — the underlying image had never actually been overwritten, just visually covered.

## Stage 4: Decoding the QR Code

I first tried `zbarimg`:

```
zbarimg extracted-001.png
```

which returned `Command 'zbarimg' not found`, suggesting `sudo apt install zbar-tools`. That install failed:

```
E: Unable to locate package zbar-tools
```

the package wasn't available through the VM's configured APT sources.

**Workaround:** rather than keep troubleshooting the package install, I displayed the extracted image on screen and scanned it with my phone's QR scanner, which decoded it immediately and returned the flag:

```
flag{********************************}
```

## Findings and Security Implications

The document's visual appearance didn't reflect what was actually stored in it. A PDF can hold multiple independent image objects, and placing one on top of another doesn't remove the original — it only obstructs the view. The red triangle was a visual cover, not a redaction.

**Security implication:** this is a real information-disclosure pattern. If sensitive content is merely covered rather than removed, anyone who inspects the file's internal structure (not just its rendered appearance) can recover it. Proper redaction has to remove the underlying data, not hide it visually.

## Challenges and Troubleshooting

| Challenge | Approach |
|---|---|
| QR code obscured by a red triangle | Investigated whether the overlay was a separate PDF object |
| Uncertainty about PDF structure | Used `pdfimages -list` to inspect embedded resources |
| QR code couldn't be scanned directly | Extracted the underlying image |
| `zbarimg` unavailable | Attempted to install the missing package |
| Package install failed | Used a phone QR scanner instead |

## Key Takeaways

1. **Visual inspection is a forensic skill in its own right** — the mismatch in sharpness and color was what pointed me toward a layered-object hypothesis before I touched the terminal.
2. **Covering content on screen doesn't remove it from the file** — an image being visually obscured says nothing about whether its underlying data is still present.
3. **Command-line tooling reveals structure a GUI viewer won't show** — `pdfimages` exposed resources the PDF viewer never surfaced.
4. **Not every obstacle needs a complicated fix** — when the intended tool (`zbarimg`) wasn't available, a phone scanner solved the actual problem just as well.
5. **Secure redaction means removing information, not covering it** — this is the room's real lesson, more than any specific command.

## Conclusion

I completed Confidential by recovering and decoding a QR code that had been visually (but not structurally) obscured inside a PDF. A visual anomaly led me to inspect the document's embedded image resources with `pdfimages`, confirm the PDF held multiple overlapping images, and extract the original QR code. After a dead end trying to install a QR decoder, a phone scan recovered the flag. The main takeaway: visually concealing information is not the same as securely removing it.
