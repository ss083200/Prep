# 02 · Data Ingestion Pipeline

> **Goal**: Master the *unglamorous but decisive* first stage of RAG — getting clean, structured text out of messy real-world sources (PDFs, HTML, Word, code, databases). You'll learn loaders, parsers, cleaning, metadata extraction, and why "garbage in → garbage out" is the iron law of RAG.
> **Prerequisites**: [RAG Architecture](01_RAG_Architecture.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Before an LLM can answer from your documents, you have to **get the text out of them** — and real documents are messy. PDFs have columns, headers, tables, and page numbers jammed together. HTML is buried in `<div>` soup and navigation menus. Word docs, slides, scanned images, code files — each needs different handling. **Ingestion** is the plumbing that turns all of that into clean text your RAG can use.

> 🧒 **Everyday analogy — prepping ingredients before cooking.**
> You can't cook a great meal by throwing in unwashed vegetables still in their packaging. Ingestion is the **washing, peeling, and chopping** — boring, but if you skip it, the final dish (your answers) is ruined. A chef spends most of their time on prep; a RAG engineer spends most of theirs on ingestion.

> 💡 **Punchline:** Ingestion = load → parse → clean → extract metadata → hand clean text to chunking. It's the least glamorous and most impactful RAG stage. Dirty text guarantees bad answers no matter how good your model is.

---

## 1. Why This Matters

- 🗑️ **Garbage in, garbage out.** If a PDF parser mangles a table into nonsense, the LLM faithfully answers from nonsense. Most "bad RAG" traces back here.
- 📦 **Sources are diverse.** Real knowledge lives in PDFs, Confluence, websites, Google Docs, Slack, databases, code repos — each with its own format quirks.
- 🏷️ **Metadata enables filtering & citations.** Capturing source, page, date, author at ingestion time powers later filtered retrieval and source attribution.
- ⏳ **It's where the time goes.** Practitioners routinely spend the majority of a RAG project on ingestion/cleaning, not on the LLM.

> 🔑 **The quality of your answers is capped by the quality of your ingested text.** This stage deserves more care than people give it.

---

## 2. The Core Concept — The Ingestion Stages

```mermaid
graph LR
    A[Source: PDF/HTML/DOCX/code/DB] --> B[Loader: read raw bytes]
    B --> C[Parser: extract text + structure]
    C --> D[Clean: strip noise, fix encoding]
    D --> E[Extract metadata: source, page, date]
    E --> F[Document: text + metadata]
    F --> G[Chunking]
```

- **Loader** — reads the raw source (open a file, fetch a URL, query a DB).
- **Parser** — extracts text *and* structure (headings, tables, lists) from the format. The hardest part for PDFs.
- **Clean** — remove boilerplate (headers/footers/nav), fix encoding, normalize whitespace.
- **Metadata extraction** — attach `source`, `page`, `title`, `date`, `author`, `url` for filtering + citations.
- **Output** — a `Document` = clean text + metadata, ready to chunk.

---

## 3. How It Works — Format by Format

Each source type has characteristic pain points:

| Source | Tool(s) | Watch out for |
|--------|---------|---------------|
| **PDF (text)** | `pypdf`, `pdfplumber`, PyMuPDF | columns merging, headers/footers, tables, broken line breaks |
| **PDF (scanned)** | OCR: `pytesseract`, AWS Textract, `unstructured` | OCR errors, layout loss; needs image→text |
| **HTML** | `BeautifulSoup`, `trafilatura`, `readability` | nav/ads/boilerplate, JS-rendered content |
| **Word/PPTX** | `python-docx`, `python-pptx`, `unstructured` | speaker notes, embedded objects |
| **Markdown/code** | native read; `tree-sitter` for code | preserve structure (headings/functions) |
| **Databases/APIs** | SQL clients, REST | join human-readable fields; respect access control |
| **Anything (one API)** | `unstructured`, `LlamaParse`, `Docling` | great defaults; verify table/quality on your docs |

> 💡 **PDFs are the hardest.** A two-column research paper or a financial table can come out scrambled. Test your parser on *your* worst documents before trusting it. Tools like **LlamaParse** and **Docling** specialize in layout-aware PDF/table parsing.

> ⚠️ **Tables are a notorious failure point.** Naive text extraction turns a table into a jumble of numbers with no row/column meaning. Use a layout-aware parser, or convert tables to Markdown/HTML so structure survives into the chunk.

---

## 4. The Mechanism — Cleaning & Metadata

**Cleaning** removes noise that would otherwise pollute embeddings and waste tokens:
- Strip repeated **headers/footers/page numbers**, navigation menus, cookie banners, ads.
- Fix **encoding** issues (mojibake, smart quotes), normalize Unicode, collapse excessive whitespace.
- Optionally drop **boilerplate** legal disclaimers if they swamp the real content.

**Metadata** captured here pays off later:

```python
Document(
    text="To reset your password, go to Settings...",
    metadata={
        "source": "user_manual.pdf",
        "page": 4,
        "title": "Account Security",
        "date": "2025-11-02",
        "url": "https://docs.example.com/security",
        "access": "public",          # ← powers multi-tenant / permission filtering
    },
)
```

This metadata enables: **filtered retrieval** ("only public docs", "only 2025"), **citations** ("manual.pdf, p.4"), and **freshness/permissions** logic in [Production RAG](07_Production_RAG.md).

> 🔑 **Capture metadata at ingestion — you can't recover the page number or source URL after the text is chunked and embedded.** Decide what you'll need (filtering, citations, access control) up front.

---

## 5. Code Example — A Small Ingestion Pipeline

PDF + HTML loaders with cleaning and metadata. `pip install pypdf beautifulsoup4 requests`.

```python
import re, requests
from pypdf import PdfReader
from bs4 import BeautifulSoup
from dataclasses import dataclass, field

@dataclass
class Document:
    text: str
    metadata: dict = field(default_factory=dict)

def clean(text: str) -> str:
    text = text.replace("\u00ad", "")               # soft hyphens
    text = re.sub(r"[ \t]+", " ", text)              # collapse spaces
    text = re.sub(r"\n{3,}", "\n\n", text)           # collapse blank lines
    return text.strip()

def load_pdf(path: str) -> list[Document]:
    reader = PdfReader(path)
    docs = []
    for i, page in enumerate(reader.pages):
        raw = page.extract_text() or ""
        docs.append(Document(clean(raw),
                    {"source": path, "page": i + 1, "type": "pdf"}))
    return docs

def load_html(url: str) -> Document:
    html = requests.get(url, timeout=10).text
    soup = BeautifulSoup(html, "html.parser")
    for tag in soup(["nav", "footer", "script", "style", "aside"]):  # strip boilerplate
        tag.decompose()
    title = soup.title.string if soup.title else url
    body = soup.get_text(separator="\n")
    return Document(clean(body), {"source": url, "title": title, "type": "html"})

# Usage
pages = load_pdf("user_manual.pdf")
web   = load_html("https://example.com/faq")
print(pages[3].text[:200], pages[3].metadata)
# → clean text + {'source': 'user_manual.pdf', 'page': 4, 'type': 'pdf'}
```

> 💡 In practice, libraries like **`unstructured`**, **LlamaParse**, or **Docling** handle dozens of formats with one API and far better table/layout handling. Roll your own to *understand* it; use a library to *ship* it. The `Document(text, metadata)` shape is standard across LangChain/LlamaIndex.

---

## 6. Common Pitfalls

- ⚠️ **Trusting the PDF parser blindly.** Always eyeball extracted text from your hardest documents (multi-column, tables, scans).
- ⚠️ **Losing tables.** Naive extraction destroys table structure. Use layout-aware parsing or convert tables to Markdown.
- ⚠️ **Keeping boilerplate.** Headers/footers/nav menus repeated on every page pollute embeddings and retrieval. Strip them.
- ⚠️ **Skipping metadata.** No `source`/`page` means no citations and no filtered retrieval later. Capture it now.
- ⚠️ **Ignoring scanned PDFs.** They have *no* extractable text — you need OCR. Detect and route them separately.
- ⚠️ **Encoding bugs.** Mojibake (`â€™` instead of `'`) silently degrades quality. Normalize Unicode.
- ⚠️ **Not handling updates.** Documents change. Plan how re-ingestion/deletion works (see [Production RAG](07_Production_RAG.md)) instead of only a one-shot load.

---

## 7. When to Use / When NOT to Use

**Invest heavily in ingestion when:** ✅ sources are PDFs/scans/tables (high parsing risk); ✅ you need citations or permission filtering; ✅ the corpus is large and diverse; ✅ answer quality is business-critical.

**Keep it light when:**
- ❌ Sources are already **clean Markdown/plain text** (e.g., a docs site you control) → minimal parsing needed.
- ❌ It's a **throwaway prototype** over a handful of files → a basic loader is fine; harden later.

> 💡 Don't over-engineer ingestion for a demo — but know it's the *first* thing to upgrade when answer quality is poor. Cleaner input beats a fancier model almost every time.

---

## 8. Exercises 🧪

1. **Parse your worst PDF.** Run `load_pdf` on a multi-column or table-heavy PDF. Inspect the output and list every defect (merged columns, scrambled tables, leaked headers).
2. **Compare parsers.** Parse the same PDF with `pypdf` and `pdfplumber` (or `unstructured`). Which preserves structure better?
3. **HTML cleaning.** Load a real article URL. Compare text *with* and *without* stripping `nav/footer/aside`. Quantify the noise removed.
4. **Table rescue.** Take a PDF table, extract it as Markdown (try `pdfplumber.extract_tables` or `unstructured`), and verify rows/columns survive.
5. **Metadata-driven citations.** Ingest 3 documents with `source`+`page`, push through the [Note 01](01_RAG_Architecture.md) RAG, and make the answer cite "source, page".

---

## 9. Resources 🔗

- 🔗 [`unstructured` library](https://docs.unstructured.io/) (free/open source) — load + parse dozens of formats with one API.
- 🔗 [LlamaParse](https://github.com/run-llama/llama_parse) (free tier) — layout-aware PDF/table parsing for RAG.
- 🔗 [Docling (IBM)](https://github.com/docling-project/docling) (free, OSS) — high-quality document conversion.
- 🔗 [LangChain Document Loaders](https://python.langchain.com/docs/integrations/document_loaders/) (free) — huge catalog of ready-made loaders.

---

➡️ **Next:** [03 · Chunking Strategies](03_Chunking_Strategies.md) — how to split clean text into the right-sized pieces, one of the highest-leverage decisions in RAG.
