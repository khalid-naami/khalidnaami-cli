# khalidnaami-cli

Official standalone **Rust CLI** (`khalidnaami` v1.0.0) for **[khalidnaami.com](https://khalidnaami.com)** — built by [Khalid Naami](https://khalidnaami.com), Founder of [KRONVEX](https://kronvex.org).

[![Rust](https://img.shields.io/badge/Language-Rust%202021-orange?style=for-the-badge&logo=rust)](./Cargo.toml)
[![MCP Powered](https://img.shields.io/badge/MCP-mcp.khalidnaami.com%2Fmcp-0ea5e9?style=for-the-badge)](https://khalidnaami.com/mcp)
[![Agent Ready](https://img.shields.io/badge/Agent--Native---json%20%2B%20SKILL.md-10b981?style=for-the-badge)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge)](./LICENSE)

---

## Highlights

- **Single Native Rust Binary:** Zero runtime dependencies (no Node.js, no Python, no OpenSSL — uses pure `rustls`).
- **Interactive REPL + `--json` Agent Mode:** Run `khalidnaami` interactively or pass `--json` to any subcommand for deterministic automation.
- **Live Code-Mode MCP Search:** Queries `https://mcp.khalidnaami.com/mcp` directly across 26 quantitative finance/AI/macro blog posts, 200 curated books, resume, and projects.
- **Offline Black-Scholes & 2nd-Order Greeks Engine:** Computes Call/Put prices + **Delta, Gamma, Vega, Theta, Rho, Vanna, and Charm** natively in microseconds.

---

## Quick Install

### Windows (PowerShell)
```powershell
irm https://khalidnaami.com/cli/install.ps1 | iex
```

### macOS / Linux
```bash
curl -fsSL https://khalidnaami.com/cli/install.sh | sh
```

### Build from Source (Rust)
```bash
cargo install --git https://github.com/khalid-naami/khalidnaami-cli
```

---

## Commands

```bash
khalidnaami                                      # Launch interactive REPL
khalidnaami doctor                               # Probe khalidnaami.com & mcp.khalidnaami.com
khalidnaami profile                              # Verified bio & KRONVEX pillars
khalidnaami search "polars" --category blog      # Live Code-Mode MCP fuzzy search
khalidnaami blog                                 # List all published articles
khalidnaami blog read 1                          # Read full article Markdown in terminal
khalidnaami books --filter taleb                 # Search 200 curated books
khalidnaami resume                               # Experience, education & selected articles
khalidnaami mcp config antigravity               # Generate MCP config for 8 AI clients
khalidnaami greeks 580 600 30 22 4.5             # Offline Black-Scholes + Vanna & Charm
khalidnaami greeks 580 600 30 22 4.5 --json      # Deterministic JSON output
```

---

## Links

- **CLI Hub:** [https://khalidnaami.com/cli](https://khalidnaami.com/cli)
- **Official MCP Server:** [khalidnaami-mcp](https://github.com/khalid-naami/khalidnaami-mcp)
- **Agent Skill:** [SKILL.md](./SKILL.md)
