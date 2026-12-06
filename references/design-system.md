# Design system

## Default Midnight Glass tokens

Use these as starting values, not a reason to override approved brand colors. Map existing component tokens rather than hard-coding every screen.

| Role | Value |
| --- | --- |
| Canvas | #0C1020 |
| Navigation glass | #13192B |
| Card surface | #1B2238 |
| Border | #303B59 |
| Primary accent | #A5B4FC |
| Primary text | #F1F3FA |
| Secondary text | #98A3BA |
| Success | #72C9A6 |
| Error | #E18B9B |

- Use a coherent spacing scale, consistent icon stroke weights and readable typography. Keep numbers aligned and action labels intact.
- Use subtle navy background gradients, matte translucent navigation and controlled artwork highlights. Avoid glowing outlines on every element, oversaturated cyan, excessive blur and ornamental animations.
- Use backdrop-filter only with a legible solid fallback. Recheck contrast against the actual composited background. Keep focus rings distinct.
- Maintain the existing order and content of screens. Adjust layout for viewport width only as needed for usability, without hiding existing functionality.
- Floating sidebar: retain all destinations and active states, provide expanded and compact icon-only modes, accessible labels/tooltips, keyboard-operable toggle, stable focus and mobile navigation. Do not change routing.
- Prefer short opacity/transform transitions; honor prefers-reduced-motion. Avoid expensive full-screen filter animation or decorative live 3D on low-power devices.
- Derive light mode independently for contrast and legibility; do not simply invert dark colors. Preserve existing theme persistence.
- Avoid introducing new frameworks, dependencies or API changes unless the user explicitly authorizes them.

## Reference authority

For Optimum Connect, the approved visual concept defines the placement of the ring, phone, dotted globe and Telegram illustration. Reuse the approved geometry. For unrelated brands, ask for or use their own artwork rather than copying Optimum branding.
