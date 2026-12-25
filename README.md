# khalidnaami CLI (`khalidnaami` / `kn` v2.1.0)

Official zero-dependency Node.js Terminal CLI built exclusively for **[khalidnaami.com](https://khalidnaami.com)** & **[mcp.khalidnaami.com/mcp](https://mcp.khalidnaami.com/mcp)** — TrueColor `ReplSkin`, KN Quant-Lattice Logo, crisp 3D `KHALID NAAMI` wordmark, 4 brand themes, and deterministic `--json` / `--output-format stream-json` agent modes.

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

## 22 Native `khalidnaami.com` Capabilities
- **Interactive TrueColor `ReplSkin`:** Run `khalidnaami` or `kn` for persistent history, Tab autocomplete, 4 palettes (`quant`, `obsidian`, `crimson`, `matrix`), `/crest`, `/theme`, and `/json`.
- **Site Archive via Live Code-Mode MCP:** `profile`, `contact`, `blog [list|read|tags|stats]`, `books [all|read|toread|search|random]`, `resume`, `experience`, `education`, `articles`, `projects`, `timeline`, `search "<q>"`.
- **Site Interactive Labs in Terminal:**
  - `zoro "<question>"` — Zoro AI Research Assistant (`/chat`) with grounded excerpts & citations.
  - `graph [tag]` — Intelligence Knowledge Graph (`/intelligence`) showing topic clusters & article links.
  - `game` (`mewtwo`) — Real-time TrueColor Mewtwo Pokéball Collector arcade (`/game`) with saved high scores.
- **Offline Quantitative Finance Engine:** `greeks` (Black-Scholes + Delta/Gamma/Vega/Theta/Rho/Vanna/Charm), `kelly`, `sharpe`.
- **MCP & System:** `doctor`, `mcp [discover|tools|call|config]`, `open [page]`, `completion [pwsh|bash|zsh]`, `crest`, `theme`, `cache`, `update`, `skill-md`.

## Testing
```sh
npm test
```

## License
MIT — Khalid Naami (`research@khalidnaami.com`)
