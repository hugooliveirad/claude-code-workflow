---
description: Research and planning workflow - from ticket research to finalized spec
argument-hint: "<spec_file>"
---

# Workflow Plan

Automates the research and planning phases from researching a ticket to producing a finalized implementation plan with answered decisions.

$spec_file or $instructions: $ARGUMENTS

## Command Behavior

This command orchestrates research, planning, and decision-making phases using separate Task agents:

### Phase 1: Research & Planning (Automated)

Launch the following agents sequentially using separate Task tool calls:

1. **Research Agent** (Task with SlashCommand tool):
   - Execute SlashCommand `/research_codebase $spec_file`
   - Gather comprehensive codebase context
   - Generate research document in local_ai_docs/research/

**WAIT** for research agent to complete.

2. **Initial Planning Agent** (Task with SlashCommand tool):
   - Execute `/plan_loop $spec_file | $instructions`
   - Create detailed implementation plan with tasks
   - Identify pending decisions that need answers

**WAIT** for planning agent to complete before proceeding to Phase 2.

### Phase 2: Decision Making (Automated)

Launch the following agent with ultrathink mode:

3. **Decision Agent** (Task with ultrathink mode):
   - Analyze all pending decisions in the spec file
   - Use maximum ultrathink to evaluate options deeply
   - Answer each pending decision with rationale
   - For each decision, add a note about a more conservative/simpler/dumber alternative approach
   - Update spec file with answers and alternative notes

**WAIT** for decision agent to complete before proceeding to Phase 3.

### Phase 3: Re-Planning (Automated)

Launch the following agent:

4. **Re-Planning Agent** (Task with SlashCommand tool):
   - Execute `/plan_loop_answer_pending $spec_file`
   - Integrate answered decisions into the plan
   - Refine tasks based on decisions made
   - Finalize implementation strategy

**WAIT** for re-planning agent to complete.

### Phase 3.5: Diff Research (Conditional - For Complex Specs)

If the spec is very complex (many tasks, touches many files, or involves significant architectural changes):

5. **Diff Research Agent** (Task with SlashCommand tool):
   - Execute `/research_diff` to understand how the codebase evolved
   - Analyze how related features were previously implemented
   - Study change patterns in researched files
   - Identify implementation approaches used in similar past work
   - Generate diff research document in local_ai_docs/research_diff/

**WAIT** for diff research agent to complete if launched.

### Phase 4: Summary (Automated)

After all automated phases complete:

1. **Present Summary**:
   - Show research findings summary
   - Show finalized plan overview
   - Show decisions made and rationale
   - List all tasks ready for implementation

2. **Next Steps Prompt**:
   ```
   Planning complete. Spec file is ready for implementation.

   To proceed with implementation, run:
   /workflow_implement $spec_file
   ```

## Important Notes

- **Sequential Execution**: Launch agents one at a time, waiting for each to complete
- **Wait Points**: Always wait for phase completion before moving to next phase
- **Spec File**: The same spec file is used throughout all phases for consistency
- **Research Document**: Generated in local_ai_docs/research/ for reference during implementation
- **Diff Research**: For complex specs, also research historical changes to understand implementation patterns
- **Ultrathink Mode**: Phase 2 requires deep thinking to make good decisions
- **Output**: Produces a fully planned spec file ready for implementation

## Task Sequencing

```
      Research
         ↓
    Initial Plan
         ↓
Answer Decisions (ultrathink)
         ↓
      Re-Plan
         ↓
  [Diff Research if complex]
         ↓
   Present Summary
```

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
