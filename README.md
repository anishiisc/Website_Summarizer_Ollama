# 🌐 Website Summarizer Using Ollama (Open-Source LLM)

A beginner-friendly Jupyter Notebook that scrapes any website and generates an AI-powered summary — entirely locally, using [Ollama](https://ollama.com) and open-source language models. No API keys. No cloud costs. Full privacy.

## What This Project Does

Give it a URL → It fetches the page → Cleans the HTML → Sends it to a local LLM → Returns a Markdown summary.

```
https://example.com  →  [Scraper]  →  [Ollama LLM]  →  📝 Summary
```

## Features

- **100% Local & Free** — Runs on your machine using Ollama, no paid APIs
- **Multiple Model Support** — Works with Llama 3.2, Mistral, Gemma 2, Phi-3, and more
- **Streaming Output** — Watch the LLM generate responses in real-time
- **Beginner-Friendly** — Every cell is thoroughly commented and explained
- **Extensible** — Includes an exercise to build an email subject line generator

## Prerequisites

| Requirement | Version | Installation |
|-------------|---------|--------------|
| Python | 3.10+ | [python.org](https://www.python.org/downloads/) |
| Ollama | Latest | [ollama.com](https://ollama.com/download) |
| Jupyter | Latest | `pip install jupyter` |

## Quick Start

### 1. Install Ollama

Download and install from [ollama.com](https://ollama.com/download), then pull a model:

```bash
# Start the Ollama server (runs in background)
ollama serve

# Pull a model (in a separate terminal)
ollama pull llama3.2
```

### 2. Clone This Repository

```bash
git clone https://github.com/anishroychowdhury/website-summarizer-ollama.git
cd website-summarizer-ollama
```

### 3. Install Python Dependencies

```bash
pip install requests beautifulsoup4 ollama jupyter
```

### 4. Launch the Notebook

```bash
jupyter notebook website_summarizer_ollama.ipynb
```

### 5. Run All Cells

Execute each cell from top to bottom (Shift + Enter). The notebook will guide you through every step.

## Recommended Models

| Model | Size | Speed | Quality | Command |
|-------|------|-------|---------|---------|
| `llama3.2` | ~2 GB | ⚡ Fast | Good | `ollama pull llama3.2` |
| `mistral` | ~4.1 GB | Medium | Very Good | `ollama pull mistral` |
| `gemma2` | ~5.4 GB | Medium | Very Good | `ollama pull gemma2` |
| `llama3.1` | ~4.7 GB | Slower | Excellent | `ollama pull llama3.1` |
| `phi3` | ~2.2 GB | ⚡ Fast | Good | `ollama pull phi3` |

## Project Structure

```
website-summarizer-ollama/
├── website_summarizer_ollama.ipynb   # Main tutorial notebook
├── README.md                         # This file
└── blog_writeup.docx                 # Companion blog article
```

## What You'll Learn

1. **Web Scraping** — Fetching and cleaning HTML with `requests` and `BeautifulSoup`
2. **Prompt Engineering** — Crafting effective system and user prompts
3. **LLM API Patterns** — The universal message format (system/user/assistant roles)
4. **Streaming Responses** — Token-by-token output for real-time display
5. **Local AI Development** — Running models on your own hardware with Ollama

## Known Limitations

- **JavaScript-heavy sites** (React, Next.js SPAs) may return minimal content. For these, consider integrating Selenium or Playwright.
- **Cloudflare-protected sites** may block scraping requests with 403 errors.
- **Very long pages** may exceed the model's context window. Consider truncating or chunking for production use.

## Credits & Acknowledgements

- Inspired by [Edward Donner's LLM Engineering Course](https://edwarddonner.com)
- Original notebook used the OpenAI API; this version is rewritten for Ollama
- [Ollama](https://ollama.com) by the Ollama team
- [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) by Leonard Richardson

## License

MIT License — feel free to use, modify, and share.

---

*Built with ❤️ using open-source tools.*
