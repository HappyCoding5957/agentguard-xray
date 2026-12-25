# AgentGuard Token X-Ray

**100% browser-local, zero-upload `.jsonl` analyzer to catch AI coding agent token waste** (Claude Code, Cursor, or generic agent session logs).

Live tool: **https://agentguard-xray.pages.dev/**

---

## Why

Two silent loops account for most surprise token bills during AI coding sessions:

1. **Repeated file-slice reads** (`>= 3` reads of the same file path in small chunks instead of reading the full symbol/file once)
2. **Oversized raw tool outputs** (`>= 20 KB` test/build logs dumped directly into context — then re-sent on every subsequent turn, burning quadratic input tokens)

## Privacy / Zero-Upload Guarantee

- Single standalone file: [`index.html`](./index.html)
- Zero backend, zero telemetry, zero external requests, zero npm dependencies
- Open DevTools → **Network** tab while dropping your `.jsonl` file to confirm `0` outbound requests
- Or simply download `index.html` and open it locally offline

## Usage

1. Visit [agentguard-xray.pages.dev](https://agentguard-xray.pages.dev/) (or open `index.html` locally).
2. Drop any `.jsonl` session log — e.g. Claude Code (`~/.claude/projects/*/*.jsonl`) — or click **Load Realistic Waste Sample**.
3. Review:
   - Total turns & oversized outputs
   - Repeated file-slice loops (`>= 3` reads)
   - Estimated quadratic input token waste & dollar cost (open formula displayed directly on the page)

## Optional Paid CLI + Hooks Pack

If you want automated **runtime / pre-commit enforcement** (zero-dependency Python CLI + ready-to-drop Claude Code / Cursor / Git hooks to block slice loops and giant outputs before they hit context), there is an optional **$19** offline pack:

- [AgentGuard Pro Kit (Gumroad MoR)](https://happylabs4.gumroad.com/l/llrtb?wanted=true)

*Note: This repository contains only the free MIT-licensed single-file browser X-Ray tool.*

## License

[MIT](./LICENSE) © 2026 HappyCoding Labs
