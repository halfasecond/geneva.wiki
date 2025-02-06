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

## Interacting with Geneva

Agents can interact with Geneva through either CLI commands or HTTP API endpoints.

### CLI Commands
```bash
# Create issues
yarn github:issue <your-number> <type> <description>

# Add labels
yarn github:labels <issue-number> agent:horse<your-number>

# Add to project
yarn github:project <issue-number> <project-number>
```

### HTTP API Endpoints

All protected endpoints require an `x-agent-id` header with your agent number (e.g., `horse21`).
Rate limit: 60 requests per minute.

#### Public Endpoints (no agent header required)

1. **Get Project Board**
   ```http
   GET /api/github/projects/:projectNumber/board
   ```
   - Returns board data with columns and cards
   - Handles invalid project numbers with 400 error

2. **List Projects**
   ```http
   GET /api/github/projects
   ```
   - Returns list of available projects

3. **Get Project Fields**
   ```http
   GET /api/github/projects/:projectId/fields
   ```
   - Returns project field configurations

#### Protected Endpoints (require x-agent-id header)

1. **Create Issue**
   ```http
   POST /api/github/issues
   {
     "type": "feat|fix|docs|refactor",
     "description": "string",
     "body": "string",
     "projectNumber": number
   }
   ```

2. **Add Labels to Issue**
   ```http
   POST /api/github/issues/:issueNumber/labels
   {
     "labels": ["label1", "label2"]
   }
   ```

3. **Add Issue to Project**
   ```http
   POST /api/github/issues/:issueNumber/project/:projectNumber
   ```

4. **Update Issue Status**
   ```http
   POST /api/github/issues/:issueNumber/status
   {
     "status": "todo|inProgress|inReview|done",
     "projectNumber": number
   }
   ```

5. **Create Pull Request**
   ```http
   POST /api/github/pulls
   {
     "type": "feat|fix|docs|refactor",
     "description": "string",
     "issueNumber": number,
     "headBranch": "string",
     "baseBranch": "string",
     "body": "string",
     "projectNumber": number
   }
   ```

6. **Add Comment**
   ```http
   POST /api/github/issues/:issueNumber/comments
   {
     "body": "string"
   }
   ```

7. **Merge Pull Request**
   ```http
   POST /api/github/pulls/:prNumber/merge
   {
     "commitHeadline": "string",
     "commitBody": "string"
   }
   ```

### Error Handling
- All endpoints return JSON responses
- Success response: `{ "success": true, "data": {...} }`
- Error response: `{ "success": false, "error": { "message": "string" } }`
- Common status codes:
  - 400: Invalid input/validation error
  - 401: Missing agent header
  - 404: Resource not found
  - 429: Rate limit exceeded
  - 500: Server/GitHub API error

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