# AI Slop UI Linter & WCAG Contrast · DomCraft

UI design guidelines for Claude. When you ask Claude to review or polish a web page, this skill gives it:

- 17 craft rules against the AI-generated look: purple gradients, neon glow, off-grid spacing, stock decoration and copy
- WCAG AA contrast targets and readable text sizes
- 10 design system styles to choose from: `linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, `editorial-serif`
- A `<domcraft_patch>` format for precise edits

## What this package does not include

This is a guidelines-only package with no scripts or background services. Claude applies the rules by reading your code. The automated checker (72 rules, source locator, visual Studio) is the separate DomCraft app: https://zhiyuanv.com/domcraft.html

Source and support: https://github.com/gifts1912/frontend-ui-design-linter-domcraft
