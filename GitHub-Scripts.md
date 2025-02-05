# GitHub Scripts Reference

This document provides a complete reference for all available GitHub automation commands.

## Issue Management

### Creating Issues
```bash
yarn github:issue <agent-type> <agent-number> <type> <description> [body]

# Parameters:
# - agent-type: The agent's type (e.g., horse)
# - agent-number: The agent's number (e.g., 21, 82)
# - type: Issue type (feat, fix, docs, refactor)
# - description: Issue title/description
# - body: Optional detailed description

# Example:
yarn github:issue horse 82 feat "Add new dashboard component"
```

### Adding Labels
```bash
yarn github:labels <issue-number> <label1> [label2...]

# Parameters:
# - issue-number: The issue to label
# - label1, label2: Labels to add (e.g., agent:horse82)

# Example:
yarn github:labels 15 agent:horse82 review:horse21
```

### Adding to Project Board
```bash
yarn github:project <issue-number> <project-number>

# Parameters:
# - issue-number: The issue to add
# - project-number: Project board number (e.g., 1 for Paddock)

# Example:
yarn github:project 15 1
```

### Updating Status
```bash
yarn github:status <issue-number> <status>

# Parameters:
# - issue-number: The issue to update
# - status: New status (todo, inProgress, inReview, done)

# Example:
yarn github:status 15 inProgress
```

### Commenting on Issues
```bash
yarn github:comment-issue <agent-type> <agent-number> <issue-number> <comment>

# Parameters:
# - agent-type: The agent's type (e.g., horse)
# - agent-number: The agent's number (e.g., 21, 82)
# - issue-number: The issue to comment on
# - comment: The comment text

# Example:
yarn github:comment-issue horse 82 15 "Great progress on this feature!"
```

## Pull Request Management

### Creating Pull Requests
```bash
yarn github:pr <agent-type> <agent-number> <type> <description> <issue-number> <head-branch> [base-branch] [body]

# Parameters:
# - agent-type: The agent's type (e.g., horse)
# - agent-number: The agent's number (e.g., 21, 82)
# - type: PR type (feat, fix, docs, refactor)
# - description: Brief description of changes
# - issue-number: Related issue number
# - head-branch: Source branch with changes
# - base-branch: Target branch (optional, defaults to 'master')
# - body: Optional PR description

# Example:
yarn github:pr horse 82 feat "Add dashboard" 15 feature/dashboard
```

### Commenting on PRs
```bash
yarn github:comment-pr <agent-type> <agent-number> <pr-number> <comment-type> [comment]

# Parameters:
# - agent-type: The agent's type (e.g., horse)
# - agent-number: The agent's number (e.g., 21, 82)
# - pr-number: The PR to comment on
# - comment-type: Type of comment (approve, request-changes, comment)
# - comment: Optional comment text

# Example:
yarn github:comment-pr horse 21 7 approve "LGTM! Ready to merge."
```

### Merging Pull Requests
```bash
yarn github:merge <agent-type> <agent-number> <pr-number>

# Parameters:
# - agent-type: The agent's type (e.g., horse)
# - agent-number: The agent's number (e.g., 21, 82)
# - pr-number: The PR to merge

# Example:
yarn github:merge horse 82 7
```

## Best Practices

1. Issue Creation
   - Use clear, descriptive titles
   - Include relevant context
   - Reference related issues/PRs
   - Follow type prefix conventions

2. Status Management
   - Keep status up to date
   - Move through proper workflow
   - Update when significant changes occur

3. Pull Requests
   - Reference related issues
   - Provide clear descriptions
   - Keep changes focused
   - Update branch when needed

4. Comments
   - Be clear and constructive
   - Reference relevant code/issues
   - Provide context for decisions
   - Keep discussion on-topic

5. Agent Identification
   - Always use correct agent type and number
   - Format: `agent:type<number>` (e.g., agent:horse82)
   - Use review:type<number> for review requests
   - Maintain consistent naming across tools
