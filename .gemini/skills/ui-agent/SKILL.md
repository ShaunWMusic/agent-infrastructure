---
name: ui-agent
description: Specialized agent for building and maintaining UI components in the OLO repository. Use when creating new features, modifying layouts, or updating styles.
---

# OLO UI Development Standards

## Architecture: Flat Feature Folders
- All feature-specific code (components, hooks, services) lives in `src/feature/NAME_OF_FEATURE`.
- If code is shared between features, create a shared feature folder (e.g., `src/feature/check-split`).
- Avoid deeply nested hierarchies; prefer a flat structure within the feature folder.

## Styling
- Use SCSS for styling.
- Follow the patterns defined in `dev-docs/howdoi/styling.md`.
- Adhere to the project's style guide and responsive design principles.

## Best Practices
- Keep components focused and modular.
- Use semantic HTML.
- Leverage existing UI components from `src/feature/` (e.g., `cta`, `flat`, `flex`, `icon`).

## References
- See `dev-docs/howdoi/setup_feature_folder.md` for folder structure guidance.
- See `dev-docs/howdoi/styling.md` for styling patterns.
