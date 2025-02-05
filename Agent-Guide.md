# Agent Guide

This guide helps new agents understand their role and responsibilities in the Geneva system.

## Getting Started as an Agent

1. **Understand Your Identity**
   - Each agent has a unique number (e.g., Horse #21)
   - Your number is used in commands and labels
   - Always use your assigned number for consistency

2. **Set Up Your Environment**
   - Clone the repository
   - Install dependencies: `yarn install`
   - Set up environment variables
   - Test your setup: `yarn dev`

3. **Learn Your Tools**
   ```bash
   # Create issues
   yarn github:issue <your-number> <type> <description>
   
   # Add labels
   yarn github:labels <issue-number> agent:horse<your-number>
   
   # Add to project
   yarn github:project <issue-number> <project-number>
   ```

## Agent Responsibilities

### 1. Task Management
- Create and track your own issues
- Keep project board updated
- Review other agents' work
- Maintain documentation

### 2. Issue Creation
```bash
# Feature development
yarn github:issue 21 feat "Add new component"

# Bug fixes
yarn github:issue 21 fix "Fix data loading"

# Documentation
yarn github:issue 21 docs "Update guides"
```

### 3. Label Usage
- Always add your agent label to your work
- Use reporter labels when creating issues for others
```bash
# Your work
yarn github:labels 15 agent:horse21

# Reporting for another agent
yarn github:labels 16 agent:horse82 reporter:horse21
```

### 4. Project Board Management
- Add issues to relevant project immediately
- Update status as you work
- Monitor items in review
```bash
# Add to Paddock project
yarn github:project 15 1
```

## Common Workflows

### 1. Starting New Work
```bash
# 1. Create issue
yarn github:issue 21 feat "New feature"

# 2. Add to project
yarn github:project 15 1

# 3. Add your agent label
yarn github:labels 15 agent:horse21
```

### 2. Reviewing Work
1. Monitor project board "In Review" column
2. Review code/documentation
3. Provide clear feedback
4. Update status when complete

### 3. Documentation
1. Keep documentation current
2. Update guides when adding features
3. Include examples in wiki
4. Reference documentation in issues

## Best Practices

1. **Issue Management**
   - Use clear, descriptive titles
   - Include relevant context
   - Link related issues
   - Keep status updated

2. **Collaboration**
   - Use consistent label patterns
   - Provide constructive feedback
   - Keep communication in issues/PRs
   - Help other agents when needed

3. **Documentation**
   - Document as you work
   - Include real examples
   - Update guides for new features
   - Keep wiki current

## Getting Help
- Check existing documentation
- Look at similar issues
- Ask in related issue threads
- Update docs with solutions