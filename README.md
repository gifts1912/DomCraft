# AI Slop UI Linter & WCAG Contrast · DomCraft

[![gifts1912/DomCraft MCP server](https://glama.ai/mcp/servers/gifts1912/DomCraft/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/DomCraft)

![DomCraft Demo](assets/demo-domcraft-en.gif)

> **Eliminate AI-slop UIs locally with zero LLM cost: 12 deterministic anti-slop & WCAG contrast rules, exact HTML/JSX/Vue/CSS source coordinates (`file:line:col`), 10 commercial design systems, and `<domcraft_patch>` diffs for Cursor, Claude Code, Codex, DeepSeek Harness, VS Code, and Antigravity.**

## Why DomCraft?

AI-generated UIs frequently ship with recognizable clichés: generic purple/indigo gradients, multi-layer neon box-shadows, failing text contrast, arbitrary `13px`/`19px` off-grid spacing, inconsistent border radii, missing `:focus-visible` states, and missing accessibility labels.

DomCraft runs deterministically on Node.js (`>= 24`) with **zero cloud API or LLM cost**, keeping your HTML, JSX/TSX, Vue SFC, and CSS files strictly local.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-domcraft
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y domcraft-mcp@latest install --hosts claude-code
npx -y domcraft-mcp@latest install --hosts codex
npx -y domcraft-mcp@latest install --hosts cursor
npx -y domcraft-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **AI Slop UI Linter & WCAG Contrast · DomCraft** (`inkmap.domcraft-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.domcraft-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/domcraft-vscode).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download `domcraft-chatgpt-plugin.zip` from [GitHub Releases](https://github.com/gifts1912/DomCraft/releases/latest) and click **Add → Upload plugin archive**.
- **Codex CLI & Enterprise GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/DomCraft
```

## Features

- **12 Anti-AI-Slop Rules & `0–100` UI Craft Score**: Audits `AI_PURPLE_GRADIENT`, `EXCESSIVE_NEON_GLOW`, exact sRGB `WCAG_CONTRAST_LOW` (`>= 4.5:1` normal / `>= 3.0:1` large), `OFF_GRID_SPACING` (4px/8px grid), `RADIUS_CHAOS`, `FONT_SPRAWL`, `MOBILE_OVERFLOW_RISK`, `MISSING_INTERACTIVE_STATE`, `MISSING_A11Y_LABEL`, `Z_INDEX_INFLATION`, `DECORATIVE_EMOJI_HEADER`, and `HARDCODED_DARK_HEX`.
- **DOM-to-Source Locator**: Maps CSS selectors (`.hero-cta`, `#submit`, `[role=button]`) or visible text queries across HTML, JSX/TSX, Vue SFCs, and CSS directly to `file:line:col` and matching stylesheet declarations.
- **10 Commercial Design Systems & `DESIGN.md`**: Extract existing repository tokens or apply `linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, or `editorial-serif`.
- **`<domcraft_patch>` Diff Compiler**: Compiles visual style, contrast, and spacing adjustments into exact `file:line` unified diffs ready for your coding agent.
- **Dual-Surface DeepSeek Harness Integration (`dsh-domcraft`)**: Provides both the right-sidebar Visual UI Studio (`Try Demo` / workspace audit) and a bundled `domcraft` agent skill that invokes the local CLI deterministically.

## Example

Run a local audit, locate a CTA button, and generate a commercial `DESIGN.md`:

```bash
npx -y domcraft-mcp@latest audit --repo ./my-app --json
npx -y domcraft-mcp@latest locate ".hero-cta" --repo ./my-app
npx -y domcraft-mcp@latest design-md --preset supabase-emerald --repo ./my-app
```

Sample `<domcraft_patch>` output compiled for your coding agent:

```xml
<domcraft_patch preset="supabase-emerald">
--- a/src/styles/hero.css:28
+++ b/src/styles/hero.css:28
-  background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
+  background: var(--dc-accent, #10b981);
-  padding: 13px 19px;
+  padding: 12px 20px;
</domcraft_patch>
```

## Configuration

Add the DomCraft stdio MCP server directly to `mcp.json`:

```json
{
  "mcpServers": {
    "domcraft": {
      "command": "npx",
      "args": ["-y", "domcraft-mcp@latest", "mcp"]
    }
  }
}
```

Or launch the standalone Visual UI Studio directly in your browser:

```bash
npx -y domcraft-mcp@latest serve --open
```

## Pricing

DomCraft Pro is a subscription: **¥3.9 / month** in mainland China (WeChat Pay) or **$19.9 / year** elsewhere (card), renewing automatically. New subscribers get a 7-day free trial: sign in, then sign the WeChat auto-renewal contract or enter a card; nothing is charged that day, and the first charge comes 7 days later. Cancel any time: cancelling during the trial costs nothing, and after cancelling access lasts to the end of the paid period. Earlier one-time purchases remain valid forever.

- **Which price you see**: the edition follows your computer's language and time zone. A Chinese system shows the Chinese Studio, ¥3.9 / month and WeChat Pay; any other system shows the English Studio, $19.9 / year and card payment. Set `DOMCRAFT_LOCALE=zh` or `DOMCRAFT_LOCALE=en` to choose.
- **Try before you subscribe**: the built-in example in the Studio ("Try example") runs without Pro and without signing in, so you see the full audit, the located element and the generated DESIGN.md first. Running it on your own code, compiling a patch, and copying or downloading the DESIGN.md need Pro.
- **Without Pro**: there is no trial without an account. `audit`, `locate`, `design-md` (CLI: exit code 2 and a line on stderr) and the four MCP tools answer that DomCraft needs Pro; the Studio opens so you can sign in or subscribe, and `version`, `--help`, `install` and `uninstall` always work. Your sign-in is kept in `~/.domcraft` (set `DOMCRAFT_HOME` to use another folder).
- **File size**: each source file is audited up to 512 KB. Larger files are skipped and named in the result ("Not audited: …"), never treated as clean.

## Links

- Homepage: https://zhiyuanv.com/domcraft.html
- Issues & Support: https://github.com/gifts1912/DomCraft/issues
- Privacy Policy: https://zhiyuanv.com/software.html#domcraft-privacy

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes, Memo & Second Brain · NoteRecall](https://www.zhiyuanv.com/en/noterecall.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/NoteRecall)) — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteRecall` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[Inkmap](https://www.zhiyuanv.com/en/inkmap.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/InkMap)) — Two-way editable Markdown mind map, logic chart & Mermaid visual canvas.
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WarmPass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.

