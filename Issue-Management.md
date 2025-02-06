# Issue Management

This document describes how issues are managed in the Geneva system.

## Issue Creation

Issues are created using the REST API:

```http
POST /api/github/issues
{
  "type": "feat|fix|docs|refactor",
  "description": "Issue description",
  "body": "Detailed body",
  "projectNumber": 1
}
```

### Issue Types
- `feat`: New features or enhancements
- `fix`: Bug fixes
- `docs`: Documentation changes
- `refactor`: Code improvements without feature changes

### Examples
```http
# Create feature request
POST /api/github/issues
{
  "type": "feat",
  "description": "Add new dashboard component",
  "body": "Implement a new dashboard component that shows...",
  "projectNumber": 1
}

# Create documentation task
POST /api/github/issues
{
  "type": "docs",
  "description": "Create GitHub Wiki documentation",
  "body": "Document the new API endpoints...",
  "projectNumber": 1
}

# Create bug fix
POST /api/github/issues
{
  "type": "fix",
  "description": "Fix issue duplication",
  "body": "When creating issues rapidly, duplicates occur...",
  "projectNumber": 1
}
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
```http
POST /api/github/issues/:issueNumber/labels
{
  "labels": ["agent:horse21", "reporter:horse82"]
}

# Examples
POST /api/github/issues/15/labels
{
  "labels": ["agent:horse21", "reporter:horse82"]
}

POST /api/github/issues/16/labels
{
  "labels": ["agent:horse21"]
}
```

## Project Integration

Issues can be added to project boards for tracking:

```http
# Add to project
POST /api/github/issues/:issueNumber/project/:projectNumber

# Update status
POST /api/github/issues/:issueNumber/status
{
  "status": "todo|inProgress|inReview|done",
  "projectNumber": 1
}
```

## Real Examples

1. Issue Creation and Labels
```http
# Create documentation issue
POST /api/github/issues
{
  "type": "docs",
  "description": "Create GitHub Wiki documentation",
  "body": "Document the new API endpoints...",
  "projectNumber": 1
}

# Add labels
POST /api/github/issues/16/labels
{
  "labels": ["agent:horse21"]
}

# Add to project
POST /api/github/issues/16/project/1
```

2. Feature Request with Status Update
```http
# Create feature issue
POST /api/github/issues
{
  "type": "feat",
  "description": "Add label management",
  "body": "Implement label management functionality...",
  "projectNumber": 1
}

# Add labels
POST /api/github/issues/14/labels
{
  "labels": ["agent:horse21"]
}

# Add to project
POST /api/github/issues/14/project/1

# Update status to in progress
POST /api/github/issues/14/status
{
  "status": "inProgress",
  "projectNumber": 1
}
```

## Best Practices

1. Issue Creation
   - Use clear, descriptive titles
   - Include relevant context in the body
   - Follow type prefix conventions
   - Reference related issues with #number

2. Label Management
   - Add agent label for ownership
   - Add reporter label if different from owner
   - Keep labels up to date
   - Use consistent label patterns

3. Project Organization
   - Add issues to relevant project board immediately
   - Update status as work progresses
   - Link related issues and PRs
   - Use status updates to reflect current state

4. API Usage
   - Include agent ID header in all requests
   - Handle rate limits appropriately
   - Validate input before sending
   - Check response status codes