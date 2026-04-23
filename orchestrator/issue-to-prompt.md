# Orchestrator: Issue to Prompt

## Purpose
Transforms a GitHub issue into structured prompts that are dispatched to the appropriate agents.

## Workflow

```
GitHub Issue
     │
     ▼
[Orchestrator]
     │
     ├──▶ architect/backend-architect.md   (architecture design)
     │
     ├──▶ feature-builder/member-feature.md (feature scaffolding)
     │
     ├──▶ api-builder/member-api.md         (API generation)
     │
     ├──▶ validator/member-validation.md    (validation rules)
     │
     └──▶ templates/issue-template.md       (output formatting)
```

## Input
A GitHub issue with the following structure (see `templates/issue-template.md`):
- **Title**: Short description of the feature
- **Body**: Detailed requirements, acceptance criteria, and context

## Output
A set of agent-specific prompts, one per downstream agent, each containing:
- Relevant context extracted from the issue
- The expected output format for that agent
- Dependencies on other agents' outputs

## Rules
- If the issue is missing required sections, request clarification before dispatching
- Dispatch agents in dependency order (architect → validator → api-builder → feature-builder)
