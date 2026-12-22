# PapersGPT

## Zotero AI Plugin & Research Agent — PDF Sidebar Chat, OCR & Deep Research

**PapersGPT** is a Zotero AI plugin and research assistant for reading papers where you already work. **New in PapersGPT 5.0:** chat with a PDF in Zotero's right sidebar, use OCR for AI-assisted reading of a specific page, and get help understanding selected text — without switching to a separate chat app.

Go from understanding one passage to investigating your entire Zotero library: ask questions across papers, explore complex topics with **Deep Research**, and send research tasks from your phone to PapersGPT running in desktop Zotero.

**Deep Research** helps you investigate a question across your papers and prepare a report with citations to review. PapersGPT automatically uses an installed and signed-in Codex first, then Claude Code if Codex is unavailable; otherwise, its built-in agent handles the research. Model configuration, provider charges and account limits can still apply.

Use the same agent for a quick question or a deeper investigation. You can also **discover and track new research** with Literature Radar, **compare multiple papers side-by-side**, and let **AutoPilot** batch-read collections overnight, with structured results saved directly into Zotero Notes.

It supports 30+ cloud LLMs (GPT-6.3, Claude 5.6, Gemini 4, DeepSeek v4.1, Grok…), built-in local models that run fully offline, or your own API key. **Quick to start:** a built-in trial of cloud AI chats — no API key needed.

PapersGPT lets you send tasks from your phone to PapersGPT in desktop Zotero. Your computer and Zotero must be running and reachable; work runs on the computer, not in a mobile Zotero app. Separately, [DocsAgent](https://apps.apple.com/us/app/docsagent/id6829574595) offers a pocket Zotero library on iPhone without a remote computer running. More details: [docsagent.app](https://www.docsagent.app).

<p align="center">
  <a href="https://github.com/papersgpt/papersgpt-for-zotero/releases/download/papersgpt-v5.1.0/papersgpt-v5.1.0.xpi"><b>Download PapersGPT 5.1.0</b></a> ·
  <a href="https://www.papersgpt.com">Website</a> ·
  <a href="https://www.papersgpt.com/quickstart">Quickstart</a>
</p>

## What's New in PapersGPT 5.0.0 — Read Papers with AI Inside Zotero

**Keep the paper in view. Ask about the passage, the page or the whole PDF.** PapersGPT 5.0.0 brings AI-assisted PDF reading into your Zotero reading workflow:

- **PDF chat in the right sidebar:** the single-paper chat interface now lives in Zotero's right sidebar, so you can read the paper and follow the conversation side by side.
- **Page-level OCR reading:** use OCR to bring a specific PDF page into an AI-assisted reading conversation. Focus your question on the page you are studying, rather than asking only about the whole document.
- **AI-assisted reading of selected text:** select a passage and ask for help understanding it. Try asking for a plain-language explanation of a dense paragraph or clarification of an unfamiliar term.

**Try it while reading:** “Explain this passage in plain language.” · “What is the main point of this page?” · “Which assumptions does this paragraph rely on?”

From close reading to an **AI research agent**: use sidebar chat for the paper in front of you, then turn to whole-library questions or Deep Research when your question spans multiple papers. Existing Codex, Claude Code and built-in agent support remains available.

OCR and AI output can contain errors. Check explanations against the original PDF; provider usage and data handling depend on your selected configuration.

[Download PapersGPT 5.1.0](https://github.com/papersgpt/papersgpt-for-zotero/releases/download/papersgpt-v5.1.0/papersgpt-v5.1.0.xpi) · [Release notes](https://github.com/papersgpt/papersgpt-for-zotero/releases/tag/papersgpt-v5.1.0) · [Installation guide](https://www.papersgpt.com/quickstart)

## PapersGPT at a Glance

| | |
| :--- | :--- |
| **What it is** | Zotero AI plugin for AI-assisted PDF reading, Deep Research, whole-library questions and new-paper tracking |
| **New in 5.0** | Right-sidebar PDF chat · page-level OCR reading · AI-assisted reading of selected text |
| **Deep Research** | Investigate complex questions across your research library and receive a report with citations to review |
| **Agent support** | Automatically uses signed-in Codex, then Claude Code, or PapersGPT's built-in agent |
| **Phone remote control** | Send tasks to PapersGPT running in Zotero on a reachable desktop computer |
| **LLM support** | 30+ cloud models (GPT-6.3, Claude Fable 5.2, Claude 5.6, Gemini 4 Carbon, Gemini 4 Hydrogen, DeepSeek v4.1, Grok, GLM 5.4, Kimi k3…) · built-in local models · Ollama · custom OpenAI-compatible APIs |
| **Privacy** | Parsing, indexing and library search run locally; data sent to a cloud provider depends on the configured model and task |
| **Scale (tested)** | 10,000 PDFs (42 GB, 170k pages) indexed in ~7 minutes; 19.5 ms average query time — [benchmark details](./benchmark.md) |
| **Integrations** | Zotero MCP Server (Claude Desktop, Claude Code, Cursor, ChatGPT desktop…) · Ollama · Agent SKILL |
| **Compatibility** | Zotero 7, 8, 9, 10 · macOS, Windows, Linux |
| **License** | AGPL-3.0 open source |

---

## Core Features

### 1. Deep Research — investigate questions across your Zotero library
Give PapersGPT a research question and get help exploring your literature, comparing evidence and preparing a report with citations. It can automatically use your signed-in Codex or Claude Code installation, or its built-in agent when neither is available. [Explore Deep Research](https://www.papersgpt.com/en/blogs/zotero-codex-claude-deep-research).

**Good fits:** surveying a subfield that spans your collection, reconciling contradictory results between papers, checking "what did we already know about X before 2023?", turning your own collection into a first-draft literature review.

**Honest notes:** Available tools and sources depend on the selected agent and configuration. Complex questions can take several minutes; review the results and citations before relying on them.

*"Go through my Cardiology collection, find where opinions differ on statin dosage for elderly patients, and summarize the positions with citations."*

### 2. Whole-Library Search — ask across every paper in your Zotero library
Ask questions across your entire Zotero library, not just the paper you have open. PapersGPT searches locally and helps you find relevant evidence across thousands of PDFs.

### 3. Literature Radar — discover & track new research
Subscribe to your research topics and Literature Radar monitors **arXiv, PubMed, Semantic Scholar, Europe PMC, Crossref, bioRxiv, medRxiv** for you. New papers arrive as a daily digest inside Zotero, visualized against your existing collections — new research finds you, instead of you chasing databases. Queries go straight from your machine to the source APIs, with no relay server.

### 4. Multi-PDF Chat & Comparison
Beyond chatting with a single PDF, you can chat with multiple PDFs at once: select several papers or an entire collection and compare **methods, results and controversies side-by-side**. Synthesize the cross-paper results into structured drafts or Zotero notes.

*"Compare the sample sizes and p-values of all 50 clinical trials in my 'Cardiology' folder."*

### 5. AutoPilot — batch-read 100+ papers overnight
Set your research question once and AutoPilot autonomously reads the whole collection, extracting hypotheses, methods and findings into **structured Zotero Notes** while you sleep. Works with cloud models or fully local LLMs, protecting your privacy.

### 6. Verifiable Evidence — click-to-jump citations
Every response — a quick chat answer or a long Deep Research report — includes precise citations; clicking one takes you straight to the exact paper being cited. Accuracy you can verify, not just trust.

### 7. Zotero MCP Server & Agent Skills
Turn your local Zotero knowledge base into a primary "skill" for agentic platforms — **Claude Desktop, Claude Code, Cursor, Windsurf, ChatGPT desktop** and any MCP-compatible client. Setup takes just a few clicks from the PapersGPT settings panel; with [mcp-zotero](https://github.com/docsagent/docsagent) you can even index and search your whole library **without launching Zotero**. See [MCP & SKILL Support](#-mcp--skill-support) below.

### 8. Control PapersGPT in Desktop Zotero from Your Phone
Send questions about a single paper or your whole library, or delegate research tasks to PapersGPT on your computer. The desktop computer and Zotero must remain running and reachable. The agent can also assist with tasks such as reproducing experiments or formatting a manuscript; results depend on your local environment and need human review. [Read the mobile remote control guide](https://www.papersgpt.com/en/blogs/remote-control-zotero-from-phone).

---

## Research with PapersGPT

- **One research agent:** ask questions about a PDF, selected papers or your whole Zotero library, and explore bigger questions with Deep Research in the same conversation.
- **Work remotely:** send tasks from your phone to PapersGPT running in desktop Zotero.
- **Privacy and choice:** library processing and search happen locally. Cloud models and external agents may receive task data according to your selected provider and configuration.

---

## Performance at Scale

Search large Zotero libraries locally. In our benchmark, a library of 10,000 PDFs was indexed in about 7 minutes, with a 19.5 ms average query time. See the report below for the test environment and details.

| Library Size | Raw Data Size | Indexing Time | Avg. Query Time | Memory (RSS) | Index Size |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1,000 PDFs | 4.2 GB | 51.5s | 13.1 ms | 353 MB | 100 MB |
| **10,000 PDFs** | **42 GB** | **421s (7m 01s)** | **19.5 ms** | **2.21 GB** | **901 MB** |

[View Detailed Scalability Report & System Specs](./benchmark.md)

---

## Models: 30+ Cloud LLMs or Fully Local & Offline

- **Cloud LLMs (30+):** GPT-6, Claude 5.5, Gemini 4, DeepSeek v4.1, Grok, GLM 5.3, Kimi k3 and more — switch seamlessly, or plug in your own API key / any custom OpenAI-compatible endpoint. Reasoning-capable models get the most out of Deep Research.
- **Built-in local models:** Gemma 4, Qwen 3.5, DeepSeek Distill, Mistral 7B, Llama 3.1 — one-click download from Hugging Face, no complex installation. Run **100% on your machine, completely offline, no API keys needed.** Local models can drive Deep Research too, though complex agentic tasks benefit from stronger cloud reasoning models.

Three ways to connect local LLMs:

1. **Integrated SOTA open-source LLMs** — select a model from the "Local LLM" option and it is downloaded from Hugging Face and launched automatically.
2. **Custom OpenAI-compatible endpoint** — connect to any privately deployed OpenAI-compatible LLM API.
3. **Ollama integration** — use any LLM running in your local Ollama instance.

**Privacy by design:** parsing, indexing and searching all happen locally; local LLMs + local document processing keep confidential research, unpublished work and institutional-compliance material on your device.

--1

## Quickstart

### Step 1: Download and Install

1. Download [PapersGPT 5.1.0](https://github.com/papersgpt/papersgpt-for-zotero/releases/download/papersgpt-v5.1.0/papersgpt-v5.1.0.xpi) (.xpi).
2. Install it into Zotero. For more details, see the [PapersGPT Quickstart guide](https://www.papersgpt.com/quickstart).

### Step 2: Ask Your Research Question

- **Deep Research** — open PapersGPT and ask a research question, e.g. *"Survey everything in my library about transformer interpretability and write a structured overview with citations."* No separate mode is needed; review the resulting report and citations.
- **Chat with a Single PDF** — open a PDF from your library and chat in Zotero's right sidebar. Click <img width="24" height="24" alt="PapersGPT button in the Zotero PDF viewer toolbar" src="https://github.com/user-attachments/assets/5658ede0-131f-481c-93f0-b4072440524e" /> on the PDF viewer's top menu, or use the shortcut:
  - **macOS:** `Command + Enter` · **Windows:** `Ctrl + Enter`
- **Read a Specific Page with OCR** — use the page-level OCR reading feature to ask about the PDF page you want to understand.
- **Understand Selected Text** — select text in the PDF and use AI-assisted reading to ask about that passage.
- **Chat with Multiple PDFs** — select multiple files or a collection in the main Zotero window (`Ctrl`+click on Windows, `Command`+click on Mac).
- **Chat with the Entire Library** — check **"Search entire library"** in PapersGPT and it will retrieve relevant documents across the whole library and synthesize an answer.
- **Literature Radar & AutoPilot** — subscribe to topics in Literature Radar, or set a research goal in AutoPilot and let it process a collection overnight.

PapersGPT automatically uses an available signed-in Codex or Claude Code installation, or its built-in agent otherwise. Model options include cloud and local models; availability, configuration and costs depend on your setup. See the [Models guide](https://www.papersgpt.com/models) for details.

### Step 3: Ask, Save and Close

- Use the built-in prompts for common tasks: Summary, Background, Literature review, Theoretical frameworks, Future directions — or type any question directly (or hand a bigger question to Deep Research).
- Save the key insights from your conversation — or the full Deep Research report — into your Zotero notes.
- When you are finished, close the PapersGPT sidebar or chat window to return to reading.

---

## MCP & SKILL Support

**MCP** lets you access your Zotero papers, Obsidian, and Apple Notes from Claude, the ChatGPT desktop app and other MCP clients — see [docsagent](https://github.com/docsagent/docsagent) for details.

**Professional [SKILL](papersgpt-for-zotero/SKILL.md)** provides various agents for connecting to your local Zotero library:

- OpenClaw users: get the skill from [ClawHub](https://clawhub.ai/papersgpt/papersgpt-for-zotero) — issues are welcome in this GitHub repo or on ClawHub.
- Users of OpenAI, Claude, Cursor, Claude Code, CodeX or Gemini CLI apps can directly copy and load the [SKILL](papersgpt-for-zotero/SKILL.md).

## FAQ

### How can I chat with a PDF in Zotero's sidebar?
Install PapersGPT 5.0.0 and open a PDF in Zotero. The single-PDF chat interface appears in the right sidebar, keeping your paper and AI conversation side by side.

### Can I use OCR to ask AI about a specific PDF page?
Yes. PapersGPT 5.0 supports AI-assisted reading of a specific PDF page using OCR. Use it to focus a question on that page, and verify the OCR and explanation against the original document.

### Can AI explain selected text in a Zotero PDF?
Yes. PapersGPT 5.0 supports AI-assisted reading of selected text. Select a passage and ask for an explanation, clarification of terminology or help understanding the argument in context.

### What is Deep Research in PapersGPT?
Deep Research helps you investigate a research question across your Zotero library, compare evidence and prepare a report with citations to review.

### Do I need to switch modes for Deep Research?
No. Chat and Deep Research share the same PapersGPT agent. Ask a quick question or describe a broader investigation in the same interface; review the results and citations.

### Does Deep Research search the web?
Deep Research can use library tools and available online sources. Web access and external tools depend on the selected agent and configuration. Review sources and citations before relying on a report.

### Does PapersGPT use Codex or Claude Code automatically?
Yes. If Codex is installed and signed in, PapersGPT uses it first. Otherwise it uses a signed-in Claude Code installation when available, or its built-in agent. Provider costs and account limits may apply.

### Can I use PapersGPT in Zotero from my phone?
Yes. PapersGPT 4.0 can send questions and research tasks from your phone to PapersGPT running in desktop Zotero. Your computer and Zotero must be running and reachable. This is separate from using a library copy in DocsAgent on iPhone. [Remote control guide](https://www.papersgpt.com/en/blogs/remote-control-zotero-from-phone).

### Can Deep Research run fully offline?
Local models can support offline research when configured locally and no online sources or cloud services are used. Available capabilities and results depend on the selected model and settings.

### What is PapersGPT?
A professional AI research tool that runs inside Zotero: it indexes your library locally, so you can run Deep Research over it, chat with a single PDF, multiple papers, or the whole library — track new research with Literature Radar and batch-read collections with AutoPilot.

### Can I chat with multiple PDFs in Zotero?
Yes. Select several papers or a whole collection and ask questions across all of them — methods, results and controversies are compared side-by-side, and answers can be saved into Zotero notes.

### Can I use AI with my Zotero library completely locally and offline?
Yes. Built-in local LLMs (Gemma 4, Qwen 3.5, Mistral 7B, Llama 3.1 and more) run entirely on your machine — PDFs, questions and responses never leave it, and parsing, indexing and searching work offline too.

### How do I do a literature review with AI and Zotero?
Three ways, by depth: chat with multiple papers at once; set a research goal in AutoPilot and let it read the collection overnight into structured Zotero Notes; or give Deep Research your review question and let it plan, search, read and draft a cited overview from your own collection.

### Can AI automatically track new papers in my research field?
Yes — subscribe to your topics in Literature Radar and get daily digests from arXiv, PubMed, Semantic Scholar, bioRxiv and more, delivered inside Zotero.

### How do I connect Zotero to Claude Desktop, ChatGPT or Cursor?
PapersGPT's built-in MCP (Model Context Protocol) Server connects your library to any MCP-compatible client — setup takes a few clicks in the settings panel. See [MCP & SKILL Support](#-mcp--skill-support).

### How large a library can PapersGPT handle?
In our benchmark, 10,000 PDFs (42 GB, 170k pages) were indexed in about 7 minutes, with an average query time of 19.5 ms. See the [scalability report](./benchmark.md).

More questions: [the PapersGPT FAQ](https://www.papersgpt.com/#faq) on papersgpt.com.

---

## Professional Compliance

PapersGPT is designed for professionals in **Research, Legal and Finance** who handle high-stakes, sensitive data:

- **Research**: Cross-reference thousands of papers while keeping your library on your own machine.
- **Finance**: Synthesize decade-long 10-K filings without cloud risk.
- **Legal**: Perform high-precision discovery across thousands of case files.

---

## Join 50,000+ Satisfied Researchers

> *"PapersGPT is one of those apps you don't realize you need until you try it. It helps me filter my Zotero library and focus on reading relevant papers at amazing speed."*
> — Pratik Narain Srivastava, Postdoctoral Researcher, University of Calgary

**Unlock Professional Capabilities** at [papersgpt.com](https://www.papersgpt.com) →

> From quick questions to Deep Research, work with your Zotero library through one AI research agent — with citations you can check.

