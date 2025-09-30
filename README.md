# Claude Code Workflow

A collection of specialized agents and workflow commands for [Claude Code](https://docs.claude.com/claude-code) that enable advanced agentic workflows for software development.

Inspired by [Cluster444/agentic](https://github.com/Cluster444/agentic).

## Overview

This repository provides a comprehensive set of tools to supercharge your Claude Code experience with:
- **Specialized Agents**: Task-focused agents for codebase analysis, research, and documentation
- **Workflow Commands**: End-to-end slash commands for planning, implementation, and review
- **Oracle Agent**: Deep code analysis and pattern detection using the codex CLI

## Installation

1. Clone this repository:
```bash
git clone https://github.com/hugocaillard/claude-code-workflow.git
cd claude-code-workflow
```

2. Copy the `.claude` directory to your project or global Claude Code configuration:
```bash
# For project-specific installation
cp -r .claude /path/to/your/project/

# For global installation (available in all projects)
cp -r .claude ~/.claude/
```

## What's Included

### Specialized Agents

Located in `.claude/agents/`:

- **codebase_analyzer.md** - Analyzes codebase implementation details
- **codebase_locator.md** - Locates specific components and features in the codebase
- **codebase_pattern_finder.md** - Finds similar implementations and usage patterns
- **custom_checks_summarizer.md** - Discovers and executes project checks with structured summaries
- **custom_diff_researcher.md** - Investigates git diffs and extracts intent
- **docs_analyzer.md** - Deep analysis of documentation for actionable insights
- **docs_locator.md** - Discovers relevant documents in project documentation
- **oracle.md** - AI-powered code analysis using the codex CLI tool
- **web_search_researcher.md** - Web search and content analysis

### Workflow Commands

Located in `.claude/commands/`:

- **workflow.md** - Complete workflow from research through planning to implementation
- **workflow_plan.md** - Research and planning workflow to create detailed specs
- **workflow_implement.md** - Implementation workflow with testing and validation
- **workflow_review.md** - Review implementations against specs for quality validation

## Usage

### Using Agents

Agents are automatically available in Claude Code through the Task tool. You can invoke them by describing your task:

```
"Research how authentication works in this codebase"
"Find all similar implementations of data fetching"
"Analyze the project documentation for API guidelines"
```

### Using Workflow Commands

Run workflow commands using slash commands in Claude Code:

```
/workflow <spec_file> | <instructions>
/workflow_plan <spec_file>
/workflow_implement <spec_file>
/workflow_review <spec_file>
```

### Example Workflow

1. **Plan**: Research and create a spec
   ```
   /workflow_plan feature-spec.md
   ```

2. **Implement**: Execute the planned tasks
   ```
   /workflow_implement feature-spec.md
   ```

3. **Review**: Validate against the spec
   ```
   /workflow_review feature-spec.md
   ```

Or run the complete workflow in one command:
```
/workflow "Add user authentication with JWT tokens"
```

## Oracle Agent

The Oracle agent provides deep code analysis using the [codex CLI tool](https://github.com/codex-cli/codex). It can:
- Analyze code patterns and architecture
- Trace execution flows
- Debug complex issues
- Suggest refactoring improvements

To use the Oracle:
```
"Use the oracle to analyze the authentication flow"
"Ask the oracle how to refactor this component"
```

## Requirements

- [Claude Code](https://docs.claude.com/claude-code) installed
- For Oracle agent: [codex CLI tool](https://github.com/codex-cli/codex) installed

## Contributing

Contributions are welcome! Feel free to:
- Add new specialized agents
- Improve existing workflow commands
- Share your custom workflows
- Report issues or suggest improvements

## License

MIT

## Acknowledgments

This project is inspired by [Cluster444/agentic](https://github.com/Cluster444/agentic), which pioneered the concept of specialized agents for Claude Code workflows.
