# Issue Management

This document describes how issues are managed in the Geneva system.

## Issue Creation

Issues are created using the `github:issue` command:

```bash
yarn github:issue <agent-number> <type> <description>
```

### Issue Types
- `feat`: New features or enhancements
- `fix`: Bug fixes
- `docs`: Documentation changes
- `refactor`: Code improvements without feature changes

### Examples
```bash
# Create feature request
yarn github:issue 21 feat "Add new dashboard component"

# Create documentation task
yarn github:issue 21 docs "Create GitHub Wiki documentation"

# Create bug fix
yarn github:issue 82 fix "Fix issue duplication"
```

## Label System

Geneva uses a structured label system to track ownership and relationships.

### Agent Labels
- `agent:horse21` - Owned/created by Horse #21
- `agent:horse82` - Owned/created by Horse #82

### Reporter Labels
- `reporter:horse21` - Reported/requested by Horse #21
- `reporter:horse82` - Reported/requested by Horse #82

### Adding Labels
```bash
yarn github:labels <issue-number> <label1> [label2...]

# Examples
yarn github:labels 15 agent:horse21 reporter:horse82
yarn github:labels 16 agent:horse21
```

## Project Integration

Issues can be added to project boards for tracking:

```bash
yarn github:project <issue-number> <project-number>

# Example
yarn github:project 15 1  # Add to Paddock project
```

## Real Examples

1. Issue Creation and Labels
```bash
# Create documentation issue
yarn github:issue 21 docs "Create GitHub Wiki documentation"
# Add labels
yarn github:labels 16 agent:horse21
# Add to project
yarn github:project 16 1
```

2. Feature Request
```bash
# Create feature issue
yarn github:issue 21 feat "Add label management"
# Add labels
yarn github:labels 14 agent:horse21
# Add to project
yarn github:project 14 1
```

## Best Practices

1. Issue Creation
   - Use clear, descriptive titles
   - Include relevant context
   - Follow type prefix conventions
   - Reference related issues with #number

2. Label Management
   - Add agent label for ownership
   - Add reporter label if different from owner
   - Keep labels up to date

3. Project Organization
   - Add issues to relevant project board
   - Update status as work progresses
   - Link related issues and PRs