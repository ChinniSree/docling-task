# Docling CLI Task — Outreachy 2026 Contribution

> Exploring Docling for document processing in RAG pipelines — a hands-on walkthrough of installation, conversion, and format comparison.

---

## What is Docling?

Docling is an open-source document processing library developed by IBM Research. It converts PDFs (and other document formats) into structured outputs like Markdown, HTML, JSON, and more. What makes it special is that it doesn't just extract raw text it  understands the layout of a document. It can detect tables, headings, figures, captions, and multi-column layouts using deep learning models.

In the context of [Ramalama](https://github.com/containers/ramalama), Docling plays a critical role in the **RAG (Retrieval-Augmented Generation)** pipeline. Before an AI can answer questions about a document, that document needs to be parsed into clean, structured text. Docling handles that parsing step, making the downstream retrieval and generation much more accurate.

---

## Source Document

For this task I used the **DocLayNet research paper** a real academic paper published by IBM Research that introduces the DocLayNet dataset for document layout analysis. I chose this paper because:

- It has **complex multi-column tables** with many rows and columns
- It contains **section headings, figure captions, and footnotes**
- It's a **multi-page academic PDF** which is a realistic RAG use case
- It's publicly available at: https://arxiv.org/pdf/2206.01062

**Download link:** https://arxiv.org/pdf/2206.01062  
**Saved as:** `sample_pdf.pdf`

---

## Environment Setup

Before installing Docling, I set up a clean Python virtual environment to keep the project isolated and avoid conflicts with other packages.

### Create the project folder

```bash
mkdir docling-task
cd docling-task
```

### Create and activate the virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

After activation, you'll notice `(venv)` appears at the start of your terminal prompt, this confirms the virtual environment is active.

![Virtual environment activated](./screenshots/Project_venv.jpg)

---

## Step 1 — Install Docling

With the virtual environment active, install Docling using pip:

```bash
pip install docling
```

This installs Docling along with all its dependencies including PyTorch, HuggingFace Hub, and other ML libraries. 

![Docling installation](./screenshots/docling_installation_1.png)
![Docling installation complete](./screenshots/docling_intsallation_2.png)

> **Note:** The total size of Docling and its dependencies is roughly 1.5–2 GB. On the first conversion run, it also downloads AI layout models (~500 MB) from HuggingFace, which is a one-time download cached in `~/.cache/docling/`.

---

## Step 2 — Check the Docling Version

Once installed, verify the version with:

```bash
docling --version
```

**Output:**
```
Docling version: 2.85.0
Docling Core version: 2.72.0
Docling IBM Models version: 3.13.0
Docling Parse version: 5.7.0
Python: cpython-314 (3.14.3)
Platform: macOS-14.4.1-arm64-arm-64bit-Mach-O
```

![Docling version](./screenshots/docling_version.png)

Docling follows a multi-package architecture:
- **docling** — the main CLI and orchestration layer
- **docling-core** — data models and document schema
- **docling-ibm-models** — the neural network models for layout detection
- **docling-parse** — low-level PDF parsing engine

---

## Step 3 — Default Conversion (Markdown)

First, copy the downloaded PDF into the project folder:

```bash
cp ~/Desktop/sample_pdf.pdf .
```

Then run the default conversion:

```bash
docling sample_pdf.pdf --output ./outputs/
```

**Terminal output:**

![Default conversion terminal output](./screenshots/sample_pdf_conversion.png)

The default output format is **Markdown**. Let's open it in VSCode to see the result:

```bash
code outputs/sample_pdf.md
```

![Markdown output in VSCode raw view](./screenshots/markdown_vscode_raw.png)

Press **Cmd + Shift + V** to see the rendered Markdown preview:

![Markdown rendered preview](./screenshots/markdown_vscode_preview.png)

### What Docling extracted:
- Section headings (`## 1 INTRODUCTION`, `## 2 RELATED WORK`, etc.)
- Paragraphs of body text
- Tables with proper row/column structure
- Figure captions
- Footnotes and page headers
- Images embedded as base64 strings

### Why Markdown is great for RAG:
Markdown is the ideal output format for feeding documents into an LLM. It strips away visual formatting noise while preserving the semantic structure (headings, tables, lists) that helps the AI understand context. It's compact, human-readable and works directly as LLM input.

---

## Step 4 — HTML Output Format

```bash
docling sample_pdf.pdf --to html --output ./outputs/
```

Open the result in your browser:

```bash
open outputs/sample_pdf.html
```

![HTML output rendered in browser](./screenshots/Browser_view_html.png)

### Differences from Markdown:

| Aspect | Markdown | HTML |
|--------|----------|------|
| File size | ~Small | ~Larger |
| Human readable | Yes | Yes (in browser) |
| Tables | Plain text `\|` format | Proper `<table>` elements |
| Headings | `##` syntax | `<h1>`, `<h2>` tags |
| Best for | RAG/LLM input | Visual review, web display |

The HTML output renders tables beautifully with proper borders and alignment. It's great for **reviewing the quality** of extraction visually, but the HTML tags add noise when feeding directly into an LLM. For RAG pipelines Markdown is still preferred.

---

## Step 5 — Additional Options & Comparisons

### 5A — JSON Export

```bash
docling sample_pdf.pdf --to json --output ./outputs/
```

View in VSCode:
```bash
code outputs/sample_pdf.json
```

![JSON output in VSCode](./screenshots/json_vscode.png)

JSON is Docling's **richest export format**. Unlike Markdown or HTML, it exposes the full internal document model:

```json
{
  "schema_name": "DoclingDocument",
  "texts": [
    {
      "label": "title",
      "text": "DocLayNet: A Large Human-Annotated Dataset",
      "prov": [{
        "page_no": 1,
        "bbox": { "l": 72.0, "t": 720.0, "r": 540.0, "b": 700.0 }
      }]
    }
  ],
  "tables": [ ... ]
}
```

Key fields in the JSON:
- **`label`** — content type (`title`, `paragraph`, `table`, `section_header`, etc.)
- **`bbox`** — exact pixel coordinates of every element on the page
- **`page_no`** — which page the element is on
- **`text`** — the extracted text content
- **`table_cells`** — individual cell data with row/column positions

This format is ideal for building custom RAG chunkers where we need control over how documents are split.

---

### 5B — Disable OCR (`--no-ocr`)

```bash
docling sample_pdf.pdf --no-ocr --output ./outputs/no_ocr/
```

View the output:
```bash
code outputs/no_ocr/sample_pdf.md
```

![No-OCR output in VSCode](./screenshots/no_ocr_vscode.png)

**Result:** The output was virtually identical to the default conversion, but noticeably faster.

| | With OCR (default) | Without OCR (`--no-ocr`) |
|---|---|---|
| Processing time | ~4–5 seconds | ~1–2 seconds |
| Output quality | Same | Same (for digital PDFs) |
| Use case | Scanned/image PDFs | Digitally created PDFs |

**When to use `--no-ocr`:** Since the PDF was digitally created (not scanned), all the text is already embedded in the file. OCR is only needed for scanned documents or image-only PDFs. Disabling it on digital PDFs cuts processing time in half with zero quality loss.

---

### 5C — DocTags Format

```bash
docling sample_pdf.pdf --to doctags --output ./outputs/doctags/
```

View the output:
```bash
code outputs/doctags/sample_pdf.doctags
```

![DocTags output in VSCode](./screenshots/doctags_vscode.png)

DocTags is Docling's **own native format** — an XML-style tag system that labels every element in the document with semantic tags like `<title>`, `<section_header>`, `<text>`, `<table>`, etc.

This is what Docling uses internally before converting to any other format. It's the most faithful representation of Docling's understanding of the document.

---

### 5D — Table Mode Comparison

Docling offers two table extraction modes:

**Fast mode:**
```bash
docling sample_pdf.pdf --table-mode fast --output ./outputs/table_fast/
```

**Accurate mode:**
```bash
docling sample_pdf.pdf --table-mode accurate --output ./outputs/table_accurate/
```
**Comparison 1 — Annotation Campaign Table:**
**Table Accurate (left) vs Table Fast (right):**
![Table comparison 1](./screenshots/table_comparison.png)

**Comparison 2 — Dataset Comparison Table:**
**Table Accurate (left) vs Table Fast (right):**
![Table comparison 2](./screenshots/table_comparison-1.png)
**Findings:**

**Key Finding:** In `--table-mode accurate`, all column 
headers and cell values are correctly identified. 
In `--table-mode fast`, column names go missing and 
cells merge incorrectly clearly visible in Comparison 2 
where `table_fast` loses column identity entirely while 
`table_accurate` preserves the full structure.

For complex academic tables, `--table-mode accurate` 
is essential for correct data extraction in RAG pipelines.

| | `--table-mode fast` | `--table-mode accurate` |
|---|---|---|
| Speed | Faster | Slower |
| Column alignment | Sometimes misaligned | Well aligned |
| Complex tables | Struggles | Handles well |
| Simple tables | Fine | Fine |



---

### 5E — Show Layout

```bash
docling sample_pdf.pdf --show-layout --to html --output ./outputs/layout/
```

Open in browser:
```bash
open outputs/layout/sample_pdf.html
```

![Show layout HTML in browser](./screenshots/layout_browser.png)

The `--show-layout` flag includes layout cluster boundary information in the output, showing how Docling detected and grouped different regions on each page.

---

### 5F — Pipeline Comparison

Docling supports multiple processing pipelines:

**Standard pipeline (default):**
```bash
docling sample_pdf.pdf --pipeline standard --output ./outputs/
```

**Legacy pipeline:**
```bash
docling sample_pdf.pdf --pipeline legacy --output ./outputs/pipeline_legacy/
```

![Legacy pipeline output in VSCode](./screenshots/pipeline_legacy_vscode.png)

**VLM pipeline** (not run — explained below):
```bash
docling sample_pdf.pdf --pipeline vlm --output ./outputs/vlm/
```

| Pipeline | Speed | Accuracy | Hardware | Best For |
|----------|-------|----------|----------|----------|
| `standard` | Medium (~4s/page) |  Excellent | CPU | Most PDFs best balance |
| `legacy` | Fast (~2s/page) | Good | CPU only | Simple PDFs, low resources |
| `vlm` | Very slow (~30-40min/page) | Best | GPU recommended | Scanned docs, handwriting, complex layouts |

**Why I skipped the VLM pipeline:**

The VLM (Vision Language Model) pipeline treats each PDF 
page as an image and uses an AI vision model to read it 
like a human would. It's powerful for scanned documents, 
handwritten notes and complex layouts but requires 
30–40 minutes per page and a powerful GPU. Since my PDF 
was digitally created, the standard pipeline gives equally 
good results in seconds. VLM is best reserved for documents 
that the standard pipeline can't handle well.

---

### 5G — Explore All Options

```bash
docling --help
```

![Docling help menu page 1](./screenshots/docling_help.png)
![Docling help menu page 2](./screenshots/docling_help_2.png)

The help menu reveals many powerful options including:
- `--from` — specify input formats (docx, pptx, html, image, pdf, etc.)
- `--to` — specify output formats (md, json, yaml, html, doctags, etc.)
- `--pipeline` — choose processing pipeline (legacy, standard, vlm, asr)
- `--ocr-engine` — choose OCR engine (easyocr, tesseract, rapidocr, etc.)
- `--enrich-formula` — enable formula extraction
- `--enrich-code` — enable code block extraction
- `--device` — choose accelerator (auto, cpu, cuda, mps, xpu)
- `--table-mode` — fast or accurate table extraction
- `--num-threads` — control parallelism


---
## Terminal History — All Commands Run

Below are the actual terminal outputs showing every command 
executed during this task:

**Commands — Part 1 (Installation, Markdown, HTML, JSON, No-OCR, DocTags):**
![Terminal commands part 1](./screenshots/terminal_history1.png)

**Commands — Part 2 (Table modes, Layout, Legacy pipeline):**
![Terminal commands part 2](./screenshots/terminal_history2.png)

---

## Complete Project Structure
```
docling-task/
├── venv/                          ← virtual environment
├── sample_pdf.pdf                 ← source document
├── README.md                      ← this file
├── screenshots/                   ← all screenshots
└── outputs/
    ├── sample_pdf.md              ← Step 3: default markdown
    ├── sample_pdf.html            ← Step 4: HTML format
    ├── sample_pdf.json            ← Step 5A: JSON format
    ├── no_ocr/
    │   └── sample_pdf.md          ← Step 5B: no OCR
    ├── doctags/
    │   └── sample_pdf.doctags     ← Step 5C: DocTags format
    ├── layout/
    │   ├── sample_pdf.html        ← Step 5E: show layout HTML
    │   └── sample_pdf.md          ← Step 5E: show layout MD
    ├── pipeline_legacy/
    │   └── sample_pdf.md          ← Step 5F: legacy pipeline
    ├── table_accurate/
    │   └── sample_pdf.md          ← Step 5D: accurate table mode
    └── table_fast/
        └── sample_pdf.md          ← Step 5D: fast table mode

```
---

## Format Comparison Summary

| Format | File Size | Human Readable | LLM Input | Table Quality | Best Use Case |
|--------|-----------|---------------|-----------|---------------|---------------|
| **Markdown** | Small | Good |  Excellent | Good | RAG pipelines, LLM context |
| **HTML** | Medium | Great (browser) | Noisy tags | Good | Visual review, web display |
| **JSON** | Large |  Verbose |  Programmatic | Best | Custom chunking, data extraction |
| **DocTags** | Medium |  XML-style |  Limited |  Good | Docling-native workflows |

---

## Key Takeaways

1. **Docling is production-grade** — handles complex tables, 
multi-column layouts and figures far better than simpler tools.

2. **Markdown is best for RAG** — clean, compact and 
LLM-friendly. Perfect for pipelines like Ramalama.

3. **JSON gives full control** — exposes bounding boxes, 
page numbers and content labels for custom chunking.

4. **Disable OCR for digital PDFs** — `--no-ocr` is 2x 
faster with zero quality loss.

5. **Use `--table-mode accurate`** — essential for complex 
multi-column tables in academic papers.

6. **VLM is a last resort** — only use it for scanned docs 
or handwriting. Standard pipeline is enough for most PDFs.

7. **Docling fits perfectly in Ramalama** — it handles the 
hard part of document parsing so the RAG pipeline can focus 
on retrieval and generation.
---

## References

- [Docling GitHub Repository](https://github.com/DS4SD/docling)
- [Docling Documentation](https://ds4sd.github.io/docling/)
- [DocLayNet Paper (source PDF)](https://arxiv.org/pdf/2206.01062)
- [Outreachy Issue #122](https://github.com/containers/ramalama/issues/122)


## Acknowledgements

I used Claude (AI assistant by Anthropic) for small assistance 
in structuring this README. All commands, screenshots, testing, 
analysis and findings are my own work done hands-on on my local 
machine.

