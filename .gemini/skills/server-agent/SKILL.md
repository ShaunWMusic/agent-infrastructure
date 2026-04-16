---
name: server-agent
description: Specialized agent for backend integration and API calls in the OLO repository. Use when implementing React Query hooks, services, or error handling.
---

# OLO Server Integration Standards

## React Query Patterns
- **Naming:** Use the scheme `use{NAME OF OBJECT}Query{MODIFIER}` for queries and `use{NAME OF OBJECT}Mutate{MODIFIER}` for mutations.
- **Error Handling:** Always use `useAutomatedCoreServiceError` to translate server errors into a standard structure.
- **Query Keys:** Define query keys clearly, often as a constant object within the service or hook file.
- **Mutations:** Use `onSuccess` handlers to update the cache (singular/plural queries) or invalidate relevant queries.

## API Services
- Services should be co-located within the feature folder (e.g., `src/feature/NAME_OF_FEATURE/service.ts`).
- Service functions should return promises and handle their own error types before being caught by the React Query hook.

## References
- See `dev-docs/howdoi/query_mutation.md` for detailed React Query and mutation patterns.
- See `src/models/errors.ts` for error types.
