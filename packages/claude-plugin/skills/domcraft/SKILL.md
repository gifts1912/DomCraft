---
name: domcraft
description: "Use when the user asks to check, review, polish or fix how a web page or component looks or reads: AI-generated look (去 AI 味), text contrast (对比度), design consistency (设计规范), readability. Gives Claude 17 UI craft guidelines for HTML/JSX/Vue/CSS (anti-AI-slop, readability, WCAG contrast targets), the names of 10 design system styles to choose from, and a <domcraft_patch> format for edits."
---

# AI Slop UI Linter & WCAG Contrast · DomCraft

Apply DomCraft's UI craft guidelines whenever reviewing, polishing, or refactoring frontend interfaces (HTML, JSX/TSX, Vue SFCs, and CSS) to eliminate AI-generated visual clichés and enforce production-grade design systems.

## 1. UI Craft Rules

1. **No Unprompted Purple/Indigo Gradients (`AI_PURPLE_GRADIENT`)**: Replace generic `#6366f1` / `#a855f7` / `linear-gradient(...purple...)` accents with intentional design tokens.
2. **No Excessive Neon Glows (`EXCESSIVE_NEON_GLOW`)**: Replace multi-layer colored `box-shadow` glows with crisp 1px borders and subtle elevation shadows.
3. **WCAG AA Contrast (`WCAG_CONTRAST_LOW`)**: Enforce sRGB relative luminance ratio >= 4.5:1 for normal text and >= 3.0:1 for large text.
4. **4px/8px Grid Spacing (`OFF_GRID_SPACING`)**: Snap arbitrary padding/margin/gap values (like `13px`, `19px`, `23px`) to 4px/8px grid multiples.
5. **Bounded Border-Radius Scale (`RADIUS_CHAOS`)**: Keep at most 4 distinct `border-radius` values per view.
6. **Controlled Typography (`FONT_SPRAWL`)**: Limit views to <= 3 font families and a coherent type scale.
7. **Mobile Viewport Safety (`MOBILE_OVERFLOW_RISK`)**: Pair fixed widths > 375px with `max-width: 100%` or `min(100%, ...)`.
8. **Interactive States (`MISSING_INTERACTIVE_STATE`)**: Ensure every `button`, `a`, and `[role=button]` defines `:hover` and `:focus-visible` states.
9. **Accessibility Labels (`MISSING_A11Y_LABEL`)**: Ensure icon buttons, form inputs, and `<img>` elements provide `aria-label`, `<label>`, or `alt`.
10. **Sane Stacking Layers (`Z_INDEX_INFLATION`)**: Avoid `z-index >= 9999`; use semantic layering tokens.
11. **Clean Headings (`DECORATIVE_EMOJI_HEADER`)**: Avoid decorative emojis inside `h1`–`h6` headings.
12. **Tokenized Dark Surfaces (`HARDCODED_DARK_HEX`)**: Replace hardcoded dark hex surfaces with `var(--dc-surface)` / `var(--dc-bg)` tokens.
13. **No Stock AI Decoration**: Avoid gradient text, colored side bars on rounded cards, cards inside cards, icon tiles stacked above headings, tiny uppercase labels above headings, radial glows, and decorative grid or stripe backgrounds.
14. **Plain Copy**: Replace stock marketing phrases and repeated "Not X. Y." lines with what the product does.
15. **Readable Text**: Body text at 14px or more, line height 1.5–1.7, 65–75 characters per line, normal letter spacing, left aligned; interface text at 12px or more.
16. **Sound Structure**: Do not skip heading levels, ship images without a source, or change borders, padding or font weight on hover.
17. **DESIGN.md First**: When the project has a `DESIGN.md`, use only its fonts, colors, radii and font sizes.

## 2. 10 Commercial Design System Presets & `<domcraft_patch>`

Choose an intentional design system (`linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, or `editorial-serif`), emit `DESIGN.md` + `:root` CSS variables, and format targeted edits with exact `file:line` unified diffs inside `<domcraft_patch>...</domcraft_patch>`.

## Scope of This Skill

This package contains written guidelines only: no checker, no scripts. Judge the code by reading it, and say that findings and contrast ratios are your own reading or calculation, not the output of DomCraft's automated checker.

## Documentation & Visual Studio

Full documentation, interactive WCAG contrast studio, and IDE integrations: https://zhiyuanv.com/domcraft.html and https://github.com/gifts1912/frontend-ui-design-linter-domcraft.
