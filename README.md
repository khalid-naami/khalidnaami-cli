# khalidnaami CLI (`khalidnaami` / `kn` v2.0.0)

Official zero-dependency Node.js Terminal CLI for **[khalidnaami.com](https://khalidnaami.com)** & **[mcp.khalidnaami.com/mcp](https://mcp.khalidnaami.com/mcp)** — 30 capabilities, TrueColor `ReplSkin`, 4 brand themes, deterministic `--json` & `--output-format stream-json` agent protocols, offline Quantitative Finance math engine, Security/SEO auditing, and terminal games.

## 1-Command Installation (Node.js >= 18, 0 Dependencies)

### Windows (PowerShell)
```powershell
irm https://khalidnaami.com/cli/install.ps1 | iex
```

### macOS / Linux
```sh
curl -fsSL https://khalidnaami.com/cli/install.sh | sh
```

### Zero-Install
```sh
curl -fsSLO https://khalidnaami.com/cli/khalidnaami.mjs && node khalidnaami.mjs doctor
```

## Highlights (30 Capabilities)
- **Interactive TrueColor `ReplSkin`:** Run `khalidnaami` or `kn` for persistent history, Tab autocomplete, 4 palettes (`quant`, `obsidian`, `crimson`, `matrix`), `/crest`, `/theme`, and `/json`.
- **Live Code-Mode MCP:** `doctor`, `profile`, `search "<q>"`, `blog [list|read <slug|#>]`, `books [read|toread|search]`, `resume`, `projects`, `timeline`, `mcp [discover|tools|call|config]`.
- **Offline Quantitative Finance Engine:** `greeks` (Black-Scholes + Delta/Gamma/Vega/Theta/Rho/Vanna/Charm), `kelly`, `sharpe`, `compound`.
- **Local AI, Security & DevOps:** `chat` (local Ollama), `bench` (SHA-256 MB/s + Prime Sieve + AI Tier), `scan` (secret leak detector), `audit <url>` (Security Headers + SEO/GEO/AEO), `hash`, `tree`.
- **Terminal Arcade:** `chess` (Alpha-Beta AI), `quiz --lang en|fr|ar`, `2048`.

## Testing
```sh
npm test
```

## Links
- CLI Docs: https://khalidnaami.com/cli
- MCP Hub: https://khalidnaami.com/mcp
- Website: https://khalidnaami.com
- KRONVEX: https://kronvex.org

## License
MIT — Khalid Naami (`research@khalidnaami.com`)
