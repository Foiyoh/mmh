## Agent skills

### Issue tracker
GitHub Issues. See docs/agents/issue-tracker.md.

### Triage labels
Five canonical triage roles. See docs/agents/triage-labels.md.

### Domain docs
Single-context layout. See docs/agents/domain.md.

## Agent delegation and context management

- Delegate independent research, implementation, and review tasks to subagents when available and appropriate. Give each a focused task, explicit scope, and fresh context window.
- Provide only relevant tickets, decisions, and files. Load additional context on demand.
- Persist decisions, progress, and results in GitHub Issues or project documentation so new sessions can resume independently.
- Coordinate implementation ownership to avoid concurrent edits to the same files.
- Run memory-intensive model requests sequentially where practical. Local Ollama runs on an RTX 4070 SUPER with 12 GB VRAM.
- Use Wayfinder for large planning efforts and follow its ticket and delegation rules. Keep each decision within a single session's available context budget.
- Verify that subagent tools are available before delegating. If unavailable, work through focused tasks in separate sessions and persist their outcomes.
- Use local filesystem and shell tools for repository files; use the configured issue tracker for tickets. Verify edits on disk before reporting completion.
