---
description: Complete workflow from research through planning to implementation
argument-hint: "<spec_file> | <instructions>"
---

If no spec_file is passed, create a new one within local_ai_docs/specs/ with SlashCommand `/workflow_plan <instructions>`.

# Workflow

Automates the complete workflow from researching a ticket to implementing it. This is a convenience command that runs both `/workflow_plan` and `/workflow_implement` sequentially.

$spec_file: $ARGUMENTS

## Command Behavior

This command orchestrates the full workflow by executing two sub-workflows. Always use the commands with the SlashCommand tool, and execute them within a Task spawn. Orchestrate the workflow with a todo list with specific examples of what should be done in each step and substep in this workflow.

### Phase 1: Planning (Automated)

Execute SlashCommand `/workflow_plan $spec_file`:
- Research the codebase
- Create initial plan
- Answer pending decisions with ultrathink
- Finalize the implementation plan

**WAIT** for planning workflow to complete.

### Phase 2: Implementation (Automated)

Execute SlashCommand `/workflow_implement $spec_file`:
- Validate the planned spec file
- Implement all tasks with continuous review
- Update spec file with results
- Present final summary

**WAIT** for implementation workflow to complete.

### Phase 3: Final Review (Automated)

Execute SlashCommand `/workflow_review $spec_file --oracle`:
- Perform comprehensive code review using oracle agent
- Oracle uses codex CLI for deep code analysis
- Validate all implementations against spec
- Generate final quality report
- Add any findings to spec file

## Important Notes

- **Sequential Execution**: Planning completes before implementation, then final review
- **Fully Automated**: Runs through all phases without user prompts
- **Spec File**: The same spec file is used throughout all phases
- **Continuous + Final Review**: Tasks are reviewed during implementation, plus comprehensive oracle review at the end
- **Sub-Commands**: For more control, use `/workflow_plan`, `/workflow_implement`, and `/workflow_review` separately

## Task Sequencing

```
/workflow_plan
         ↓
/workflow_implement
  (includes task-level reviews)
         ↓
/workflow_review --oracle
  (comprehensive final review)
```

## Example Usage

```bash
# Full automated workflow with comprehensive review
/workflow local_ai_docs/specs/feature-spec.md

# Or run phases separately for more control
/workflow_plan local_ai_docs/specs/feature-spec.md
# Review the plan, then:
/workflow_implement local_ai_docs/specs/feature-spec.md
# Finally:
/workflow_review local_ai_docs/specs/feature-spec.md --oracle
```

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
