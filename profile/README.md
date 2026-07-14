<div align="center">

# Kit for AI

**Turn anything into AI-ready knowledge — and give every AI agent a memory.**

[![CI](https://github.com/kitforai/kitforai/actions/workflows/ci.yml/badge.svg)](https://github.com/kitforai/kitforai/actions/workflows/ci.yml)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fkitforai.com&label=kitforai.com)](https://kitforai.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/kitforai/kitforai/blob/main/LICENSE)
[![MCP](https://img.shields.io/badge/MCP-ready-blueviolet)](https://kitforai.com/llm-setup)

[Website](https://kitforai.com) · [Docs](https://kitforai.com/docs) · [Playground](https://kitforai.com/reference) · [Changelog](https://kitforai.com/changelog)

</div>

---

## Our mission

AI agents are only as good as what they know — and today their knowledge dies with every session. **Kit for AI** turns your documents, pages, and conversations into clean, structured, searchable knowledge that stays private, answers with citations, and follows your agents everywhere: one API key, every AI tool you use.

## What we build

| | Feature | What it does |
|---|---|---|
| 📄 | **Document conversion** | PDF, Word, Excel, PowerPoint, images (OCR), web pages, and YouTube → clean Markdown or schema-shaped JSON |
| 📚 | **Knowledge bases** | Hybrid semantic search over your documents, built for RAG — every answer grounded in your own content |
| 🧠 | **Agent memory** | `remember` / `recall` over MCP — persistent memory any agent can write to and read across sessions |
| 💬 | **Grounded chat** | Chat with a knowledge base and get answers that cite the exact passages they came from |
| 🗂️ | **Spaces** | Keep client and project knowledge fully isolated — each agent sees only its own bases |
| 🔌 | **MCP + REST + SDK** | One API key across the [MCP server](https://kitforai.com/llm-setup), the REST API, and the TypeScript SDK |

## Public repositories

| Repository | What's inside |
|---|---|
| [**kitforai**](https://github.com/kitforai/kitforai) | The developer hub — [`@kitforai/sdk`](https://github.com/kitforai/kitforai/tree/main/packages/sdk) (typed TypeScript client), the [Claude Code plugin](https://github.com/kitforai/kitforai/tree/main/plugins/kit-for-ai), MCP setup guides, examples, and `llms.txt` |

## Get started in 60 seconds

```bash
# Claude Code — plugin (MCP tools + usage skill)
/plugin install kit-for-ai@kitforai
```

Or wire the MCP server into Cursor, Windsurf, or any MCP client: **[kitforai.com/llm-setup](https://kitforai.com/llm-setup)** — grab an API key at [kitforai.com/app/settings](https://kitforai.com/app/settings) (starts with `kfa_`).

---

<div align="center">

Made for builders who want their AI to actually *know things*. · [Security policy](https://github.com/kitforai/kitforai/blob/main/SECURITY.md)

</div>
