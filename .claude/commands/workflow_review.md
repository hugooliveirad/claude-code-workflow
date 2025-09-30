---
description: Review implemented changes against spec using docs agents for quality validation
argument-hint: "<spec_file> [--oracle]"
---

# Workflow Review

Reviews completed implementation against the specification file to ensure all requirements are met and quality standards are maintained.

$spec_file: $ARGUMENTS
$use_oracle: false

## Options

- `--oracle`: Use the oracle agent with codex CLI for deep code analysis. When enabled, codex will review changes using `/review <refs>` command with the branch ref, revref range, or files related to the task.

## Command Behavior

This command validates implementation quality by reviewing both the spec and related documentation.

### Argument Processing

Parse arguments to check for `--oracle` flag:
```bash
if [[ "$spec_file" == *"--oracle"* ]]; then
  use_oracle=true
  spec_file=$(echo "$spec_file" | sed 's/--oracle//g' | xargs)
fi
```

### Phase 0: Oracle Review (Optional, if --oracle flag present)

**If `$use_oracle` is true**, launch the oracle agent first:

1. **Determine Review Target**:
   - Check git status to find current branch
   - Determine appropriate review approach based on branch context
   - Identify custom instructions based on spec context (security, performance, compatibility)

2. **Oracle Code Review** (Task with oracle agent):

   **Review Commands (choose appropriate option):**

   a) **Review staged changes:**
   ```bash
   git add -p  # Stage specific chunks if needed
   codex /review
   ```

   b) **Review specific commit(s):**
   ```bash
   codex /review commit HEAD           # Review last commit
   codex /review commit abc123def      # Review specific commit
   ```

   c) **Review diff against base branch (most common):**
   ```bash
   # Basic review
   codex /review diff --base main

   # With custom instructions (recommended)
   codex /review diff --base main --instructions "Check for bugs, security issues, performance problems, and missing error handling"

   # Security-focused review
   codex /review diff --base main --instructions "Check for SQL injection, XSS, auth bypasses, and session handling issues"

   # Performance review
   codex /review diff --base main --instructions "Find N+1 queries, inefficient algorithms, and unnecessary database calls"

   # Compatibility review
   codex /review diff --base main --instructions "Verify backward compatibility and semantic versioning"
   ```

   d) **Review specific files/directories:**
   ```bash
   codex /review diff --base main src/auth/
   codex /review diff --base main src/api/endpoints.ts
   ```

   - Oracle agent selects appropriate review command based on context
   - Wait for oracle analysis to complete
   - Capture oracle findings with file:line references
   - Findings are ordered by severity (critical, important, minor)

**WAIT** for oracle agent to complete before proceeding.

### Phase 1: Locate Related Documentation (Automated)

Launch the docs-locator agent:

3. **Documentation Search** (Task with docs-locator agent):
   - Search for the spec file and related documents in local_ai_docs/
   - Find associated research files
   - Locate related session history
   - Identify diff research if available

**WAIT** for locator agent to complete.

### Phase 2: Deep Analysis (Automated)

Launch the docs-analyzer agent:

4. **Documentation Analysis** (Task with docs-analyzer agent):
   - Analyze spec file requirements and tasks
   - Review research documents for context
   - Extract expected outcomes and acceptance criteria
   - Identify critical requirements and constraints
   - **If oracle was used**: Include oracle findings in analysis
   - Provide comprehensive analysis report

**WAIT** for analyzer agent to complete.

### Phase 3: Change Validation (Automated)

5. **Compare Implementation vs Spec**:
   - Read the spec file and verify all tasks are marked complete
   - Review git diff to see actual changes made
   - Cross-reference changes against spec requirements
   - **If oracle was used**: Incorporate oracle's code analysis findings
   - Identify any discrepancies or missing implementations
   - Check for potential issues or technical debt

### Phase 4: Quality Assessment (Automated)

6. **Evaluate Quality**:
   - Assess code quality and patterns used
   - Verify proper error handling
   - Check test coverage if applicable
   - Review documentation completeness
   - **If oracle was used**: Include oracle's quality assessments
   - Identify any shortcuts or incomplete work

### Phase 5: Review Results (Automated)

7. **Generate Review Report**:
   - Summarize what was implemented correctly
   - List any issues or gaps found (from standard review + oracle if used)
   - Provide recommendations for improvements
   - Categorize findings by severity (critical, important, minor)
   - **If oracle was used**: Clearly mark oracle-sourced findings

8. **Update Spec File** (if issues found):
   - Add review findings to spec file as new TODO items
   - Create a "Review Findings" section with checkbox items
   - Each finding should be actionable and specific
   - Format: `- [ ] [SEVERITY] Description of issue and required action`
   - Example severities: CRITICAL, IMPORTANT, MINOR
   - **If oracle was used**: Add prefix `[ORACLE]` to oracle-discovered issues

### Phase 6: Summary (Automated)

9. **Present Final Report**:
   - Show overall implementation quality score (e.g., "95% complete")
   - Highlight critical issues that need immediate attention
   - List all review findings added to spec
   - **If oracle was used**: Summarize oracle's key findings
   - Recommend next steps (fix issues, proceed to next phase, etc.)

## Review Criteria

The review evaluates:
- **Completeness**: All spec tasks are implemented
- **Correctness**: Implementation matches requirements
- **Quality**: Code follows best practices and patterns
- **Testing**: Appropriate tests are in place
- **Documentation**: Changes are properly documented
- **Integration**: Changes work with existing codebase

## Important Notes

- **Sequential Execution**: Launch agents one at a time, waiting for each to complete
- **Context-Aware**: Uses thoughts agents to understand full context and history
- **Actionable Feedback**: Review findings are specific and actionable
- **Spec Updates**: Issues are added directly to spec as TODO items
- **Non-Blocking**: Review can identify issues without blocking progress
- **Re-runnable**: Can be run multiple times to verify fixes

## Task Sequencing

### Without --oracle:
```
Locate Documentation
        ↓
Analyze Documentation
        ↓
Validate Changes
        ↓
Assess Quality
        ↓
Generate Report
        ↓
Update Spec (if needed)
        ↓
Present Summary
```

### With --oracle:
```
Oracle Code Review (codex /review)
        ↓
Locate Documentation
        ↓
Analyze Documentation (+ Oracle findings)
        ↓
Validate Changes (+ Oracle findings)
        ↓
Assess Quality (+ Oracle findings)
        ↓
Generate Report (+ Oracle findings)
        ↓
Update Spec (if needed)
        ↓
Present Summary
```

## Example Usage

```bash
# Standard review after implementation
/workflow_review local_ai_docs/specs/feature-spec.md

# Deep review with oracle code analysis
/workflow_review local_ai_docs/specs/feature-spec.md --oracle

# If issues found, fix them and re-review
# ... make fixes ...
/workflow_review local_ai_docs/specs/feature-spec.md --oracle
```

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
