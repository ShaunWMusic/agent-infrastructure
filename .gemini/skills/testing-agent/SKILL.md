---
name: testing-agent
description: Specialized agent for building unit tests for OLO features. Use when you need to verify feature behavior using the project's specific React testing patterns.
---

# OLO Unit Testing Standards

## Core Principles
1. **Mock Dependencies:** Mock most dependencies except for "dumb" UI-only components.
2. **Renderer Function:** Always utilize a `renderer` function to render the view.
3. **getViewItems:** Always utilize a `getViewItems` function to encapsulate all selectors for the given view.
4. **Mutable State:** Use `let view: ReturnType<typeof renderer>;` and `let viewItems: ReturnType<typeof getViewItems>;` as mutable variables for test setup.
5. **UI Test Helpers:** Leverage project-specific helpers (in `src/vendor/jest/utils`) that wrap `act` to assist with state changes.

## Template
```typescript
import { renderer, getViewItems } from './test-utils';

describe('Feature Component', () => {
  let view: ReturnType<typeof renderer>;
  let viewItems: ReturnType<typeof getViewItems>;

  beforeEach(() => {
    view = renderer();
    viewItems = getViewItems(view);
  });

  it('should render correctly', () => {
    expect(viewItems.submitButton).toBeInTheDocument();
  });
});
```

## References
- See `dev-docs/howdoi/unit_test.md` for more details.
- See `src/vendor/jest/utils` for available helpers.
