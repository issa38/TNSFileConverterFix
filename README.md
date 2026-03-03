# PDF to TNS Converter

## Overview

A desktop GUI application that converts PDF files into TNS files for use on
Texas Instruments Nspire calculators. It extracts text from a PDF and packages
it into a TNS archive (a ZIP file containing `document.xml`) that can be
transferred to a TI-Nspire device.

---

## Requirements

| Dependency | Version | Install |
|---|---|---|
| Python | 3.x | [python.org](https://www.python.org/downloads/) |
| PyQt5 | latest | `pip install PyQt5` |
| PyMuPDF | latest | `pip install PyMuPDF` |

> **Note:** The README previously listed `PyPDF2` and `Pillow` — these are
> **not** used by this project. Install `PyMuPDF` (imported as `fitz`) instead.

---

## Installation

```bash
# 1. Clone the repository
git clone <repo-url>
cd TNSFileConverter

# 2. Install dependencies
pip install PyQt5 PyMuPDF
```

---

## Usage

```bash
python Convertor.py
```

The application opens a GUI window with three sections:

```
┌─────────────────────────────────────────┐
│   Drag and Drop PDF Files Here          │  ← Drop zone
├─────────────────────────────────────────┤
│ Files:                                  │  ← Queued file list
│  myDocument.pdf                         │
│  anotherFile.pdf                        │
├─────────────────────────────────────────┤
│              [ Convert ]                │  ← Start conversion
└─────────────────────────────────────────┘
```

**Step-by-step:**

1. Run the script — a window titled "File Converter" opens.
2. Drag one or more `.pdf` files from File Explorer and drop them onto the
   dashed drop zone. The file names appear in the list below.
3. Click **Convert**.
4. For each PDF, a `.tns` file is created in the **same directory as the
   source PDF** (e.g., `myDocument.pdf` → `myDocument.pdf.tns`).
5. Check the terminal/console for success or error messages.

---

## How It Works

Conversion follows this pipeline for each file:

```
PDF file
   │
   ▼
extractText()          — PyMuPDF reads all pages and concatenates text
   │
   ▼
createXmlFile(text)    — Wraps text in XML, writes to temp_xml/document.xml
   │
   ▼
convertToTns()         — Packages document.xml into a ZIP archive
   │                      saved with the .tns extension, then
   ▼                      cleans up the temp_xml directory
output.pdf.tns         — Ready to transfer to TI-Nspire
```

### TNS File Structure

TNS files are ZIP archives. This converter produces an archive with one entry:

```
output.pdf.tns  (ZIP archive)
└── document.xml
```

`document.xml` format:

```xml
<?xml version="1.0" encoding="utf-8"?>
<document>
    <text>... extracted PDF text ...</text>
</document>
```

---

## Known Limitations

- **Text only** — images, diagrams, and formatted layouts in the PDF are not
  preserved. Only raw text is extracted.
- **No TI-Nspire XML schema** — the `document.xml` uses a simplified format,
  not the official TI-Nspire namespace schema. The file will transfer but may
  not render as a native Nspire document.
- **Output filename** — the output is named `<original>.pdf.tns`. You may want
  to rename it to `<original>.tns` after conversion.
- **No duplicate detection** — dropping the same file twice adds it to the
  queue twice and converts it twice.

---

## Disclaimer

This script is provided as-is without any warranties. Use it at your own risk.
The authors are not responsible for any damage or loss resulting from the use
of this script.

---

## Contributors

- [Sathariels](https://github.com/Sathariels)
- [AkashCyber08](https://github.com/Akashcyber08)
- [Nithilan.dev](https://nithilan.dev)

Feel free to contribute by forking and submitting pull requests.
