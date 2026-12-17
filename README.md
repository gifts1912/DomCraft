# AI Slop UI Linter & WCAG Contrast · DomCraft

[![gifts1912/DomCraft MCP server](https://glama.ai/mcp/servers/gifts1912/DomCraft/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/DomCraft)

![DomCraft Demo](assets/demo-domcraft-en.gif)

> **Eliminate AI-slop UIs locally with zero LLM cost: 72 deterministic anti-slop & WCAG contrast rules, exact HTML/JSX/Vue/CSS source coordinates (`file:line:col`), 10 commercial design systems, and `<domcraft_patch>` diffs for Cursor, Claude Code, Codex, DeepSeek Harness, VS Code, and Antigravity.**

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

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download `domcraft-chatgpt-plugin.zip` from [GitHub Releases](https://github.com/gifts1912/frontend-ui-design-linter-domcraft/releases/latest) and click **Add → Upload plugin archive**.
- **Codex CLI & Enterprise GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/frontend-ui-design-linter-domcraft
```

## Features

- **72 rules & `0–100` UI Craft Score**, no LLM calls:
  - **57 read the source**: stock AI looks (purple gradients, neon glow, gradient text, side-stripe cards, nested cards, icon tiles), stock copy in English and Chinese, exact sRGB `WCAG_CONTRAST_LOW` (`>= 4.5:1` normal / `>= 3.0:1` large) including Tailwind classes and inherited colors, 4px grid spacing, line height, letter spacing, text size, heading order, accessibility labels, broken images and hover jumps.
  - **4 compare the code with `DESIGN.md`** when the project has one: fonts, colors, radii and font sizes.
  - **11 check the rendered page** when you give a URL: script errors, content that never appears, covered or overflowing text, text against the screen edge, long lines and lone last words. They use the Chrome or Edge already on your machine, headless, with a temporary profile. Findings point back to the source line when it can be identified.
  - 63 of them are decided by the open source [Impeccable](https://github.com/pbakaus/impeccable) detection engine (Apache-2.0), bundled as WebAssembly. Tailwind classes are resolved with the official [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) compiler (MIT). License texts are in `THIRD_PARTY_NOTICES.txt`.
  - Rules that did not run are listed as not checked, never as passed. Keep something on purpose with a `domcraft-ignore RULE_ID` comment.
- **DOM-to-Source Locator**: Maps CSS selectors (`.hero-cta`, `#submit`, `[role=button]`) or visible text queries across HTML, JSX/TSX, Vue SFCs, and CSS directly to `file:line:col` and matching stylesheet declarations.
- **10 Commercial Design Systems & `DESIGN.md`**: Extract existing repository tokens or apply `linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, or `editorial-serif`.
- **`<domcraft_patch>` Diff Compiler**: Compiles visual style, contrast, and spacing adjustments into exact `file:line` unified diffs ready for your coding agent.
- **Dual-Surface DeepSeek Harness Integration (`dsh-domcraft`)**: Provides both the right-sidebar Visual UI Studio (`Try Demo` / workspace audit) and a bundled `domcraft` agent skill that invokes the local CLI deterministically.

## Example

Run a local audit, locate a CTA button, and generate a commercial `DESIGN.md`:

```bash
npx -y domcraft-mcp@latest audit ./my-app --json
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

DomCraft Pro is a one-time purchase with lifetime access: **¥19.9** in mainland China (WeChat Pay) or **$5** elsewhere (card), with a **7-day full refund** and no recurring subscription.

- **Which price you see**: the edition follows your computer's language and time zone. A Chinese system shows the Chinese Studio, ¥19.9 one-time lifetime and WeChat Pay; any other system shows the English Studio, $5 one-time lifetime and card payment. Set `DOMCRAFT_LOCALE=zh` or `DOMCRAFT_LOCALE=en` to choose.
- **Free, with no sign-in**: auditing your own code (Studio, `audit` command, `domcraft_audit` tool, VS Code command) with all 72 rules, the 0–100 score, contrast results and suggested fixes. The built-in example ("Try example") also shows the source locator and a generated DESIGN.md.
- **Needs Pro**: the source locator, DESIGN.md with the 10 design systems, reskin preview and the patch compiler, on your own code. Without Pro, `locate` and `design-md` (CLI: exit code 2 and a line on stderr) and the three matching MCP tools say so; the Studio opens so you can sign in or buy, and `version`, `--help`, `install` and `uninstall` always work. Your sign-in is kept in `~/.domcraft` (set `DOMCRAFT_HOME` to use another folder).
- **File size**: each source file is audited up to 512 KB. Larger files are skipped and named in the result ("Not audited: …"), never treated as clean.

## Links

- Homepage: https://zhiyuanv.com/domcraft.html
- Issues & Support: https://github.com/gifts1912/frontend-ui-design-linter-domcraft/issues
- Privacy Policy: https://zhiyuanv.com/software.html#domcraft-privacy
