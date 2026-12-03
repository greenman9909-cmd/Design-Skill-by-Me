<div align="center">

# Design Skill by Me

### A UI/UX design workflow for Claude Code

**From first wireframe to final accessibility audit.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-D97757?style=flat-square)
![Tools](https://img.shields.io/badge/Tool%20catalog-21-6366F1?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-UI%2FUX-0F766E?style=flat-square)

[Quick start](#quick-start) · [Toolbox](#the-toolbox) · [Workflow](#the-workflow) · [Skill source](SKILL.md)

</div>

---

## Why this skill?

Design Skill by Me helps Claude Code approach interface work systematically: understand the product, plan the experience, choose compatible tools, implement polished interactions, and validate the result.

It brings together a curated reference catalog of **21 open-source tools** without requiring every dependency to be installed.

## Quick start

**macOS / Linux**

```bash
git clone https://github.com/greenman9909-cmd/Design-Skill-by-Me.git
mkdir -p ~/.claude/skills/ui-ux-studio
cp Design-Skill-by-Me/{SKILL,TOOLS}.md ~/.claude/skills/ui-ux-studio/
```

**Windows PowerShell**

```powershell
git clone https://github.com/greenman9909-cmd/Design-Skill-by-Me.git
$target = Join-Path $HOME '.claude\skills\ui-ux-studio'
New-Item -ItemType Directory -Force -Path $target
Copy-Item Design-Skill-by-Me\SKILL.md,Design-Skill-by-Me\TOOLS.md -Destination $target
```

In Claude Code, invoke:

```text
/ui-ux-studio
```

Example prompt: “Redesign this dashboard using its existing component system. Improve responsive layouts, keyboard navigation and loading states.”

## The workflow

```mermaid
flowchart LR
    A[Wireframe] --> B[Design tokens]
    B --> C[Components]
    C --> D[Interactions]
    D --> E[Test and audit]
```

| Stage | Deliverable |
| --- | --- |
| 01 — Plan | User flows and wireframes |
| 02 — Define | Typography, color, spacing and semantic tokens |
| 03 — Build | Responsive, reusable components |
| 04 — Refine | Accessible forms, motion and interactions |
| 05 — Validate | User-focused tests and performance audits |

## The toolbox

| Area | Tools |
| --- | --- |
| Visual design | [Excalidraw](https://github.com/excalidraw/excalidraw), [GrapesJS](https://github.com/GrapesJS/grapesjs) |
| Tokens and styling | [Style Dictionary](https://github.com/style-dictionary/style-dictionary), [UnoCSS](https://github.com/unocss/unocss), [daisyUI](https://github.com/saadeghi/daisyui) |
| Components and accessibility | [Mantine](https://github.com/mantinedev/mantine), [Chakra UI](https://github.com/chakra-ui/chakra-ui), [React Aria](https://github.com/adobe/react-spectrum), [Base UI](https://github.com/mui/base-ui) |
| Forms and data | [React Hook Form](https://github.com/react-hook-form/react-hook-form), [TanStack Table](https://github.com/TanStack/table), [TanStack Virtual](https://github.com/TanStack/virtual), [Uppy](https://github.com/transloadit/uppy) |
| Motion and interactions | [Vaul](https://github.com/emilkowalski/vaul), [Swiper](https://github.com/nolimits4web/swiper), [React Spring](https://github.com/pmndrs/react-spring) |
| Icons and advanced interfaces | [Phosphor](https://github.com/phosphor-icons/react), [Tiptap](https://github.com/ueberdosis/tiptap), [React Flow](https://github.com/xyflow/xyflow) |
| Testing and quality | [Testing Library](https://github.com/testing-library/react-testing-library), [Lighthouse](https://github.com/GoogleChrome/lighthouse) |

See [TOOLS.md](TOOLS.md) for the standalone catalog. Choose tools that fit the existing project rather than installing all 21.

## Repository structure

```text
Design-Skill-by-Me/
├── README.md    # Overview and installation
├── SKILL.md     # Claude Code workflow instructions
└── TOOLS.md     # Design and development reference catalog
```

## Credits and licensing

The referenced projects belong to their respective maintainers and have their own licenses. They are linked, not bundled or automatically installed. Review compatibility and licensing before adopting a tool.

Issues and suggestions for improving the workflow are welcome.
