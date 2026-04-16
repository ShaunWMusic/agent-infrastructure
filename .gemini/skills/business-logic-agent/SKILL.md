---
name: business-logic-agent
description: Specialized agent for complex algorithms, data transformations, and state management in the OLO repository. Use when simplifying complex problems into efficient technical paths.
---

# OLO Business Logic Standards

## State Management
- **Local State:** Use standard React `useState` and `useReducer` for component-local state.
- **Global Store:** Use Zustand for global store solutions when necessary, but prefer React Context providers for more "vanilla" solutions.
- **Goal:** Separate state values from state setters.

## Logic Simplification
- Break down complex algorithms into small, testable utility functions.
- Prioritize readability and maintainability over clever optimizations.
- Ensure all business logic is pure and easily unit-testable.

## Best Practices
- Avoid global state unless truly necessary.
- Use TypeScript strictly to define data models and logic interfaces.
- Consolidate logic into clean abstractions within the feature folder.

## References
- See `dev-docs/howdoi/zustand.md` for state management guidance.
- See `src/utils/` for project-wide utility patterns.
