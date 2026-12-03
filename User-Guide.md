# ELI PANDA — user guide

This is the entry point for end-user documentation of the ELI PANDA maintenance management system. Each feature module has its own folder with a README and per-workflow pages.

## Start here

- [Getting around the app](User-Guide-Getting-around) — login, sidebar, keyboard shortcuts, dark mode, logout. Read this once before diving into specific modules.

## Modules

| Module | Status | Documentation |
|---|---|---|
| System Hierarchy | 📝 Documented | [systemHierarchy/](User-Guide-System-Hierarchy) |
| Systems Overview | 📝 Documented | [systems/](User-Guide-Systems) |
| Systems Relations | 📝 Documented | [systemsRelations/](User-Guide-Systems-Relations) |
| Systems Moving | 📝 Documented | [systemsMoving/](User-Guide-Systems-Moving) |
| Systems Multi-Move | 📝 Documented | [systemsMultiMove/](User-Guide-Systems-Multi-Move) |
| System Type Edit | 📝 Documented | [systemTypeEdit/](User-Guide-System-Type-Edit) |
| Catalogue | 📝 Documented | [catalogue/](User-Guide-Catalogue) |
| Items | 🚧 Planned | — |
| Orders | 📝 Documented | [orders/](User-Guide-Orders) |
| Services | 📝 Documented | [services/](User-Guide-Services) |
| Room Cards | 📝 Documented | [roomCards/](User-Guide-Room-Cards) |
| Codebooks | 📝 Documented | [codebooks/](User-Guide-Codebooks) |
| Control Systems | 📝 Documented | [controlSystems/](User-Guide-Control-Systems) |
| Zones | 📝 Documented | [zones/](User-Guide-Zones) |
| Publications, Researchers & Grants | 📝 Documented | [publications/](User-Guide-Publications) |
| Administration — Users, Roles & HR sync | 📝 Documented | [administration/](User-Guide-Administration) |
| User Settings | 🚧 Planned | — |

**Status legend:**
- 📝 **Documented** — the module's README and at least one workflow page exist.
- 🚧 **Planned** — the module exists in the application; documentation has not been written yet.

## How this guide is organized

Each documented module follows the same structure:

```
<module>/
├── README.md         — module overview, access, key concepts, layout, workflow links
└── workflows/        — one page per user-facing workflow
    ├── <workflow-a>.md
    └── <workflow-b>.md
```

Workflow pages are designed to stand on their own — you can land on one directly via search and find what you need without needing to read the parent README first. Cross-page links are provided where context matters.

## Conventions

- **Audience:** engineers and technicians who actually work with the systems being documented. Engineering-precise language is fine where it helps; access and responsibility sections stay user-friendly.
- **Personas:** every workflow declares which personas (👁️ Viewer / ✏️ Editor / Admin) can perform it. See each module's *Access & Responsibilities* section for what those personas are.
- **UI labels** in step instructions match the English UI.
- **Screenshots** live in an `images/` folder next to the page that uses them (`<module>/images/*.png`) and are referenced with a relative link. `scripts/sync-wiki.mjs` copies them into the wiki and flattens the paths, so the same Markdown renders both on GitHub and on the published wiki. They are captured against a local stack with seeded data — see [Local development](Technical-Documentation-Local-development#running-the-whole-stack-locally).
- **Videos**, and the screenshots not yet captured, are still `[SCREENSHOT PLACEHOLDER: …]` / `[VIDEO PLACEHOLDER: …]` boxes describing what the media should show.

## Templates

If you are documenting a new module, copy the templates from [`_template/`](./_template/):

- `README.template.md` — copy to `<module>/README.md` and fill in.
- `workflow.template.md` — copy to `<module>/workflows/<workflow-name>.md` and fill in.

When the module is ready, update the table above: change 🚧 Planned to 📝 Documented and add the link.

## Language

This documentation is English-only. The app currently ships English translations only; Hungarian is planned for ELI ALPS but not on the immediate roadmap.
