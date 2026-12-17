# AI Slop UI Linter & WCAG Contrast · DomCraft — One-Click MCP Installation Guide (`llms-install.md`)

DomCraft (`domcraft-mcp`) is a 100% local Node.js (>= 24) MCP server and deterministic UI craft engine for Cursor, Claude Code, Codex, DeepSeek Harness (`dsh`), VS Code, and Google Antigravity. It runs 72 anti-AI-slop & exact sRGB WCAG contrast rules, maps HTML/JSX/Vue/CSS nodes to exact `file:line:col` coordinates, applies 10 commercial design system presets (`linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, `editorial-serif`) to emit `DESIGN.md`, and compiles `<domcraft_patch>` diffs at zero cloud LLM cost.

## MCP Configuration (`cline_mcp_settings.json` / `mcp.json`)

```json
{
  "mcpServers": {
    "domcraft": {
      "command": "npx",
      "args": ["-y", "domcraft-mcp@latest", "mcp"],
      "disabled": false,
      "autoApprove": [
        "domcraft_audit",
        "domcraft_locate_element",
        "domcraft_generate_design_md",
        "domcraft_compile_patch",
        "domcraft_open"
      ]
    }
  }
}
```

## Tools Exposed Over `stdio`

1. `domcraft_audit`: Compute a 0–100 UI Craft Score across 72 anti-AI-slop & WCAG AA contrast rules.
2. `domcraft_locate_element`: Map CSS selectors or text queries across HTML, JSX/TSX, Vue, and CSS to `file:line:col`.
3. `domcraft_generate_design_md`: Extract existing repository tokens or apply a commercial preset into `DESIGN.md` and `:root` CSS variables.
4. `domcraft_compile_patch`: Compile visual style, spacing, and contrast adjustments into an exact `<domcraft_patch>` diff.
5. `domcraft_open`: Start or reuse the local Studio UI on `127.0.0.1` and return its URL.
