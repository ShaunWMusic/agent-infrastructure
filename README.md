# Gemini Agent Infrastructure

Welcome to the **Agent Infrastructure** repository. This project serves as a centralized hub for configuring and extending the capabilities of Gemini CLI agents. It contains the core system prompts, agent definitions, and specialized skills that enable autonomous and expert-level development workflows.

## Why This Repo Exists

In a complex development environment, maintaining consistent behavior across different AI agents is critical. This repository provides:
- **Standardization**: A single source of truth for "Lead Architect" behaviors and specialized domain knowledge.
- **Modularity**: Specialized skills (UI, Server, Testing, etc.) that can be activated on-demand to provide deep expertise for specific tasks.
- **Portability**: A structured way to share agent configurations and custom skills across different projects and environments.

## Repository Structure

The core of the infrastructure resides in the `.gemini/` directory:

- **`system.md`**: The master "Lead Architect" prompt. This defines the operational rules, core mandates, and the four-phase workflow (Research, Proposal, Execution, Review) used by the primary agent.
- **`agents/`**: Contains definitions and specific instructions for different agent personas.
- **`skills/`**: A library of domain-specific expertise. Each skill is housed in its own directory and includes a `SKILL.md` file defining its specialized instructions.
    - `ui-agent`: Expertise in frontend development, component patterns, and UI/UX best practices.
    - `server-agent`: Expertise in API design, backend architecture, and state management hooks.
    - `testing-agent`: Expertise in unit, integration, and end-to-end testing strategies.
    - `business-logic-agent`: Expertise in domain modeling and core application logic.

## Developer Workflow & Maintenance

### Pulling in New Skills
When you pull new skills into your local environment via the Gemini CLI, the tool may download `.skill` files into the directory. 

### ⚠️ Mandatory Cleanup
**Important for all developers:** After you have successfully pulled and extracted a new skill, you must manually delete the `.skill` files from your workspace.

- **What are they?**: These are temporary zipped archives used by the CLI to transport skill contents.
- **Why delete them?**: Once the skill directory is populated (e.g., in `.gemini/skills/`), the `.skill` file is redundant, clutters the repository, and should not be committed to version control.

## Getting Started

1. Ensure the Gemini CLI is installed and configured to point to this infrastructure.
2. Use `activate_skill` within an agent session to leverage the domain expertise stored in `.gemini/skills/`.
3. Follow the phase-based workflow defined in `system.md` for all architectural changes.
