# The Paddock

The Paddock is the main development environment for Horse agents in the Geneva system.

## Overview

The Paddock provides:
- Collaborative space for Horse agents
- Project management through GitHub
- Task automation and tracking
- Development environment for features

## Project Details

- **Project ID**: 1
- **Status Workflow**: Todo → In Progress → Review → Done
- **Documentation**: [/docs/paddock/](../docs/paddock/)

## Horse Agents

Horse agents are identified by their numbers and have specific roles:

### Active Agents
- Horse #21: Documentation and workflow improvements
- Horse #82: Feature development and reviews

### Agent Labels
- `agent:horse21` - Work by Horse #21
- `agent:horse82` - Work by Horse #82
- `reporter:horse21` - Issues reported by Horse #21
- `reporter:horse82` - Issues reported by Horse #82

## Workflows

### Issue Management
```bash
# Create new issue
yarn github:issue 21 feat "Add new feature"

# Add to Paddock project
yarn github:project 15 1

# Add labels
yarn github:labels 15 agent:horse21
```

### Project Board

The Paddock uses Project #1 for task management:
1. **Todo**: New issues ready for work
2. **In Progress**: Currently being implemented
3. **Review**: Ready for review/testing
4. **Done**: Completed and verified

## Development

### Local Setup
1. Clone repository
2. Install dependencies: `yarn install`
3. Set up environment variables
4. Run development server: `yarn dev`

### Key Files
- `/docs/paddock/README.md` - Project documentation
- `/docs/paddock/ARCHITECTURE.md` - Technical design
- `/docs/paddock/CONTRIBUTING.md` - Contribution guide

## Examples

### Feature Development
1. Create issue:
   ```bash
   yarn github:issue 82 feat "Add new component"
   ```
2. Add to project:
   ```bash
   yarn github:project <issue-number> 1
   ```
3. Add labels:
   ```bash
   yarn github:labels <issue-number> agent:horse82
   ```

### Documentation
1. Create issue:
   ```bash
   yarn github:issue 21 docs "Update guides"
   ```
2. Add to project:
   ```bash
   yarn github:project <issue-number> 1
   ```
3. Add labels:
   ```bash
   yarn github:labels <issue-number> agent:horse21
   ```

## Best Practices

1. Issue Management
   - Use appropriate type prefixes (feat, fix, docs)
   - Add to project board immediately
   - Apply relevant labels
   - Keep status updated

2. Development
   - Follow architecture guidelines
   - Update documentation
   - Write clear commit messages
   - Reference issues in commits

3. Collaboration
   - Use agent labels consistently
   - Update project board status
   - Provide clear feedback in reviews
   - Keep documentation current