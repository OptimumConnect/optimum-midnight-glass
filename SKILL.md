---
name: optimum-midnight-glass
description: >-
  Redesign existing web interfaces from approved visual references without changing functionality. Use for screenshot-to-code, dashboard or landing-page redesign, dark navy glass UI, glassmorphism, collapsible navigation, independent 3D-style illustrations, responsive themes, frontend visual QA and anti-slop refinement. Do not use for backend-only work, infrastructure or unrequested product changes.
license: CC-BY-4.0
compatibility: Designed for Codex and Claude Code. Requires access to the target frontend source for implementation; a local browser is recommended for verification. No mandatory external service or script.
metadata:
  author: OptimumConnect
  version: "0.3.0"
---

# Optimum Midnight Glass

Implement a reference-driven visual redesign of an existing product. Work with the user's stack, approved images and current UI. The Optimum Connect examples demonstrate the default navy-glass style; other projects retain their own approved identity.

## Non-negotiable priorities

1. Preserve existing routes, labels, information, data bindings, permissions, forms, actions, disabled states, tariff prices, payment/device/referral flows and authentication. Do not invent widgets or transfer content between pages. Only presentation changes and explicitly requested visual interactions are in scope.
2. Follow the user's approved reference before generic design advice. For Optimum Connect, use deep navy, pale blue/lavender accents, dimensional illustrations, glass-backed icons and floating collapsible navigation. Teal examples guide artwork placement, not the default palette. Preserve the approved circular ring and dot geometry.
3. Apply Taste Skill, Unslop and Frontend Design principles as quality checks, not permission to redesign the product. Concentrate rich materials in meaningful artwork; avoid neon everywhere.
4. Work in an isolated prototype or authorized development branch. Never access production secrets or databases, deploy, initiate paid CI or use paid APIs without specific permission. Use synthetic data, mask identifiers, and keep private application code out of public skill examples.

## Workflow

1. **Inspect:** read project instructions, existing frontend source and relevant tests. Inventory every visible field, action and state for the requested pages. Inspect the approved reference; capture baseline screenshots if a browser is available. If essential input is missing, identify the gap and do not invent facts or silently switch visual direction.
2. **Plan:** map each original section and control to its redesigned counterpart. Choose tokens, artwork placement and responsive behavior. Read [design-system.md](references/design-system.md).
3. **Implement:** reuse the current framework, components and routes. Use real UI elements for all content and controls; never use a full screenshot as the interface. Use separate, licensed visual assets; follow [visual-assets.md](references/visual-assets.md) for geometry, alpha and export checks.
4. **Review:** compare the rendered result with the approved reference at equivalent viewport, theme and state. Refine spacing, typography, artwork, contrast and motion, following [visual-qa.md](references/visual-qa.md).
5. **Verify:** exercise existing interactions locally, including desktop/mobile navigation, keyboard focus, themes, selections, filters, modals, disabled/error states and reduced motion. Run relevant project tests where available. Do not perform live transactions.
6. **Report:** list changed files, preserved behavior, test results with actual evidence, before/after screenshots if available, unresolved differences and any unverified claims. Do not declare pixel-perfect fidelity or production readiness without evidence.

## Tool selection

- Codex and Claude Code: use their normal file-editing, shell and browser capabilities, subject to the host sandbox and user permissions. Do not assume a specific MCP server, tool name, JS REPL or plugin is installed.
- Use existing browser tooling or local Playwright/Chromium when available. If unavailable, complete safe static checks and explicitly mark browser QA as not run.
- For artwork, prefer existing approved assets; use ImageGen or Spline only when available and authorized. If unavailable, use suitable SVG/CSS or ask for an approved asset instead of claiming to have generated a 3D render. Product Design image-to-code requires its supported environment.
- Do not automatically install dependencies, execute remote scripts, disable sandboxing or download external content just to satisfy a design rule. No paid tools or GitHub Actions are required by this skill.

## Reference guides

Read only the guides relevant to the task. Use [design-system.md](references/design-system.md) for styling, [visual-assets.md](references/visual-assets.md) for illustration preparation, [visual-qa.md](references/visual-qa.md) for acceptance tests, and [upstream.md](references/upstream.md) for optional complementary guidance and attribution. Public previews in [images/](images/) are examples, not application source or live data.

## Boundaries

This is an instruction-only Agent Skill, not an executable design engine, a VPN implementation or an official Codex/Claude plugin. It does not install, bundle or run other skills. The host agent performs the work and the available tools determine what can actually be verified.
