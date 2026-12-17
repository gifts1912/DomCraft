# Changelog

## 0.1.7 (2026-12-16)

- Auditing your own code is now free, with no sign-in and no limit: all 12 rules, the 0–100 score, contrast results and suggested fixes, in VS Code, the Studio, the command line and coding agents.
- The source locator, DESIGN.md, reskin preview and patch compiler still need Pro. The Studio no longer opens with the Pro dialog; it appears when you use one of these.

## 0.1.6 (2026-12-16)

- Tailwind text and background classes are now checked for WCAG contrast, including colors inherited from parent elements. Pairs whose background is unknown are not reported.
- Buttons whose text comes from a variable, such as `<button>{title}</button>`, are no longer reported as missing a label.
- DomCraft Pro is a one-time purchase with lifetime access: ¥19.9 in mainland China or $5 elsewhere, with a full refund within 7 days. Earlier subscriptions keep working.
- Pro can be bought when DomCraft is opened from Claude or Antigravity. In Codex the page offers sign-in and a link about Pro.

## 0.1.5 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.4 (2026-12-14)

- Migrate Official MCP Registry namespace to `com.zhiyuanv/domcraft` and mirror public repo on GitLab.

## 0.1.3 (2026-12-14)

- DomCraft Pro is now a subscription: ¥3.9 / month in mainland China or $19.9 / year elsewhere, with a 7-day free trial for new subscribers. Cancel any time. Earlier one-time purchases remain valid forever. The trial without an account is gone.
- Built-in example results can now be viewed without a subscription.

## 0.1.2 (2026-12-12)

- The first paid command says the trial has started. Color fixes stay in the patch, both reserve buttons are found, and stylesheets over 512 KB name that limit.

## 0.1.1 (2026-12-11)

- New store title "AI Slop UI Linter & WCAG Contrast · DomCraft", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.
- Empty input no longer audits the built-in example, and a design-system patch never lowers text contrast.

## 0.1.0

- Initial release of Visual UI Editor & Design System · DomCraft (`inkmap.domcraft-vscode`).
- Added 12 deterministic anti-AI-slop & exact sRGB WCAG 2.1 contrast rules.
- Added HTML/JSX/Vue/CSS DOM-to-source component locator (`file:line:col`).
- Added 10 commercial design system presets, `DESIGN.md` generator, `<domcraft_patch>` compiler, and bilingual Studio webview.
