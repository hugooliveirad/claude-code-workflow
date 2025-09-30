---
description: Implementation workflow - executes all tasks from a planned spec file
argument-hint: "<spec_file>"
---

# Workflow Implement

Automates the implementation of all tasks from a finalized spec file. Expects the spec file to be already planned and have pending decisions answered.

$spec_file: $ARGUMENTS

## Pre-requisites

This command expects the spec file has been prepared via `/workflow_plan` or manual planning, with:
- All research completed
- All pending decisions answered
- Tasks clearly defined and ready for implementation

## Command Behavior

### Phase 1: Context Priming (Automated)

Before implementation, gather relevant historical context:

1. **Locate Relevant Documentation** (Task with docs-locator agent):
   - Search local_ai_docs/ for related research, specs, and sessions
   - Identify relevant past decisions and implementations
   - Find related diff research and pattern documentation

**WAIT** for locator agent to complete.

2. **Analyze Documentation** (Task with docs-analyzer agent):
   - Extract actionable insights from found documents
   - Identify reusable patterns and approaches
   - Surface relevant constraints and decisions
   - Prime context for implementation

**WAIT** for analyzer agent to complete.

### Phase 2: Validation (Automated)

3. **Validate Spec File**:
   - Read the spec file
   - Verify tasks are defined
   - Check for unanswered pending decisions
   - If validation fails, report issues and exit

### Phase 3: Implementation (Automated)

Proceed automatically with full implementation:

4. **Full Implementation** (separate Task for each task group):
   - Launch Task to execute `/implementation_loop $spec_file`
   - Implementation benefits from primed historical context
   - Each Task completes its assigned tasks sequentially
   - Each Task verifies spec file is correctly updated and formatted
   - Continue until all tasks are done or blocked

5. **Task-Level Review** (after each major task or task group):
   - After completing each task (or group of related tasks), assess task complexity
   - **For complex/large tasks**: Run `/workflow_review $spec_file --oracle`
     - Tasks involving: new features, architectural changes, security-sensitive code, >100 LOC
     - Oracle provides deep code analysis via codex CLI
   - **For simple/small tasks**: Run `/workflow_review $spec_file`
     - Tasks involving: bug fixes, documentation, configuration, <50 LOC
     - Standard review without oracle overhead
   - If review identifies issues, add them to spec as new tasks
   - Continue implementation if issues are minor, or address critical issues immediately

6. **Final Summary**:
   - Present completion status
   - List all completed tasks
   - Highlight any blockers or issues encountered
   - Show commit summary
   - Summary of review findings across all tasks

## Important Notes

- **Pre-Planning Required**: This command does NOT do research or planning - use `/workflow_plan` first
- **Context Priming**: Uses docs-locator and docs-analyzer to gather relevant historical context
- **Historical Learning**: Leverages past research, specs, and implementation patterns
- **Fully Automated**: Runs through all implementation tasks without user prompts
- **Task Verification**: Each implementation Task verifies spec file is correctly updated and formatted
- **Spec File Updates**: Implementation results are recorded in the spec file
- **Commits**: Changes are committed as implementation progresses
- **Continuous Review**: Each task/task group is reviewed after completion to catch issues early
- **Adaptive Review**: Uses oracle for complex tasks, standard review for simple tasks to optimize time

## Task Sequencing

```
 Locate Documentation
         ↓
 Analyze Documentation
         ↓
   Validate Spec
         ↓
  Implement Task/Group
         ↓
  Review Task (--oracle for complex, standard for simple)
         ↓
  Address Critical Issues (if any)
         ↓
  [Repeat for each task/group]
         ↓
   Final Summary
```

## Example Usage

```bash
# First, plan the work
/workflow_plan local_ai_docs/specs/feature-spec.md

# Then, implement the plan
/workflow_implement local_ai_docs/specs/feature-spec.md
```

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
