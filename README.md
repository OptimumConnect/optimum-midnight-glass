# Optimum Midnight Glass

**A reference-driven frontend design skill for atmospheric glass interfaces — without sacrificing product behavior.**

[Русская версия](README.ru.md) · [Skill instructions](SKILL.md) · [License](LICENSE.md)

![Midnight Glass dashboard — rendered prototype](images/dashboard.webp)

Midnight Glass brings a disciplined dark-navy visual language, frosted navigation, dimensional illustrations and restrained interaction design to existing web applications. It was developed for the Optimum Connect design exploration and is shared as a standalone set of instructions for AI coding assistants and designers.

## What the skill does

- Preserve existing routes, content, controls, permissions and business logic while changing the visual layer.
- Recreate an approved visual target rather than invent a generic dashboard.
- Use reusable navy-glass tokens, consistent icon treatments and original, independent illustration assets.
- Support collapsible navigation, accessible states, light/dark themes, responsive layouts and reduced motion.
- Review rendered screenshots and exercise existing interactions before sign-off.
- Keep work isolated from production, sensitive data and unapproved paid services.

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

## Use the skill

Read [SKILL.md](SKILL.md) and supply it to your assistant with an approved screenshot, the corresponding UI source and the functional constraints. In an environment supporting local agent skills, add the standalone skill folder to that environment's documented skill directory. In ordinary chat, attach the instructions as reference material. No package installation, API key, or external script is required to read the skill.

Example brief:

> Apply Optimum Midnight Glass to this existing dashboard. Match the approved screenshot, preserve every route, field, action and state, create independent illustrations, and verify the resulting UI in an isolated browser. Do not modify the backend or deploy.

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
