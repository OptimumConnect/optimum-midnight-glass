# Optimum Midnight Glass

**A reference-driven frontend design skill for atmospheric glass interfaces — without sacrificing product behavior.**

[Русская версия](README.ru.md) · [Skill instructions](SKILL.md) · [License](LICENSE.md)

**Skill v0.3.0 · Agent Skills · Codex / Claude Code · CC BY 4.0**

[Installation](#installation--codex-and-claude-code) · [Capabilities](#what-the-skill-does) · [Visual examples](#visual-direction)

![Midnight Glass dashboard — rendered prototype](images/dashboard.webp)

Midnight Glass brings a disciplined dark-navy visual language, frosted navigation, dimensional illustrations and restrained interaction design to existing web applications. It was developed for the Optimum Connect design exploration and is shared as a standalone set of instructions for AI coding assistants and designers.

## What the skill does

| Capability | What the agent is instructed to deliver |
| --- | --- |
| Reference-to-code | Reproduce an approved screenshot or design in real, editable frontend components. |
| Visual-only redesign | Preserve routes, labels, data, forms, actions, permissions and business rules. |
| Midnight Glass system | Reusable dark-navy tokens, matte glass, controlled highlights, consistent icons and accessible typography. |
| Independent illustrations | Ring, globe, phone, paper plane and other approved assets with clean edges and correct transparency. |
| Navigation and motion | Floating collapsible sidebar, accessible interactions and restrained transitions. |
| Responsive themes | Desktop, tablet, mobile, light/dark themes and reduced-motion behavior. |
| Anti-slop refinement | Apply Taste Skill, Unslop and Frontend Design principles without overriding the approved design. |
| Visual and functional QA | Compare rendered screenshots and exercise existing controls locally when browser tools are available. |
| Safe implementation | Isolate changes, avoid production data and unapproved paid tools, report evidence and limitations. |

Suitable for dashboards, account portals, SaaS interfaces, landing pages and Telegram Mini Apps. Works with existing HTML/CSS/JS or component frameworks such as React, Vue and Svelte; no framework migration is required. Capabilities are agent instructions, not built-in rendering or test automation.

## Visual direction

| Rendered subscription view | Rendered collapsed navigation |
| --- | --- |
| ![Subscriptions](images/subscriptions.webp) | ![Collapsed navigation](images/collapsed-menu.webp) |

### Independent illustrations

![Glass ring, smartphone, dotted globe and paper plane](images/illustrations.webp)

Artwork belongs inside the design, not behind every button. Keep navigation, typography and controls quiet; concentrate rich materials in meaningful illustrations. The original interface text and controls remain real, accessible UI elements, not raster images.

### Mobile and design target

<img src="images/mobile.webp" alt="Rendered mobile prototype" width="270">

![Generated design concept](images/visual-concept.webp)

The mobile and desktop screenshots above are from the standalone v0.2 prototype. The final image is a **generated visual concept**, not a production screenshot. Displayed values are examples for design review; they should not be used to infer live service state. The prototype is not a verified production integration.

## Installation — Codex and Claude Code

The repository root is a single Agent Skills-compatible skill folder. Install it into an existing agent environment. No extra API key, npm dependency or MCP server is required by Midnight Glass itself.

### Quick install (optional Skills CLI)

With Node.js 22.20+ and npm installed, run from your target project:

```bash
npx skills add https://github.com/OptimumConnect/optimum-midnight-glass --skill optimum-midnight-glass -a codex
# Or install for Claude Code:
npx skills add https://github.com/OptimumConnect/optimum-midnight-glass --skill optimum-midnight-glass -a claude-code
```

Add `-g` for personal/global installation. This uses the third-party [Skills CLI](https://github.com/vercel-labs/skills); review it before running. For a Git-only installation, use the commands below.

### Codex — Git-only installation

From your target project's root (Bash, macOS, Linux, WSL or Git Bash):

```bash
mkdir -p .agents/skills
git clone https://github.com/OptimumConnect/optimum-midnight-glass.git .agents/skills/optimum-midnight-glass
```

For all local projects, replace `.agents/skills` in both commands with `"$HOME/.agents/skills"` as the directory prefix. Start Codex or reload/restart it if the skill is missing. In Codex CLI/IDE, use `/skills` or type:

```text
$optimum-midnight-glass Redesign this dashboard to match the attached reference. Preserve every existing function and verify locally.
```

### Claude Code — Git-only installation

From your target project's root:

```bash
mkdir -p .claude/skills
git clone https://github.com/OptimumConnect/optimum-midnight-glass.git .claude/skills/optimum-midnight-glass
```

For all local projects use `$HOME/.claude/skills` instead. Start Claude Code; find it in `/skills` or invoke:

```text
/optimum-midnight-glass Match the attached reference without changing existing content or business logic. Verify the result locally.
```

### Windows PowerShell (Git required)

Run from the target project's root. Choose the destination for your agent:

```powershell
$dir = ".agents/skills/optimum-midnight-glass" # Codex
# $dir = ".claude/skills/optimum-midnight-glass" # Claude Code
New-Item -ItemType Directory -Force (Split-Path $dir) | Out-Null
git clone https://github.com/OptimumConnect/optimum-midnight-glass.git $dir
```

For a personal installation, use `$HOME/.agents/skills/optimum-midnight-glass` or `$HOME/.claude/skills/optimum-midnight-glass` as `$dir`. Use the appropriate Windows home directory, not the Windows path from WSL.

### Update and verify

For a Git clone, review upstream changes and run `git -C .agents/skills/optimum-midnight-glass pull --ff-only` (substitute your actual installation path). For a Skills CLI install, use its documented `npx skills update` command. Do not clone over an existing directory. To remove a skill, remove only its installed folder or use the installer that created it.

Verify that the installed directory contains `SKILL.md`, `references/` and (for Codex metadata) `agents/openai.yaml`. Open the skill list and try an explicit invocation with a harmless local UI task. Do not disable sandboxing. Cloud sessions need the skill available in their own environment; local global installs do not automatically carry over.

Docs: [Codex skills](https://developers.openai.com/codex/skills) · [Claude Code skills](https://code.claude.com/docs/en/skills) · [Agent Skills specification](https://agentskills.io/specification).

### Use without installation

In ordinary chat, attach [SKILL.md](SKILL.md) and relevant files from [references/](references/) with an approved reference and the target frontend source. The other referenced skills and image/browser tools are optional, not installed by Midnight Glass.

Example brief:

> Apply Optimum Midnight Glass to this existing dashboard. Match the approved screenshot, preserve every route, field, action and state, create independent illustrations when tools permit, and verify the resulting UI in an isolated browser. Do not modify the backend or deploy.

## Workflow

1. Inventory existing UI and capture baseline screenshots.
2. Define visual tokens and approved artwork placement.
3. Implement a presentation-only prototype with reusable components.
4. Check typography, spacing, contrast and motion against the reference.
5. Run isolated functional and visual browser checks; document remaining differences.

## References and credits

Midnight Glass draws on [Unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (CC BY 4.0), [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design). See [NOTICE.md](NOTICE.md) for attribution and other tool references. Third-party skills and their executable scripts are not bundled or installed by this repository.

## Scope and license

This is a documentation-only public skill with illustrative previews, not the Optimum Connect VPN source code. No production configuration, credentials, CI workflows, subscription records, or deployment scripts are included. The written skill and documentation are licensed under CC BY 4.0; see [LICENSE.md](LICENSE.md) for the scope of the license and branding notes.
