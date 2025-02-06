# REST API Reference

This document provides a complete reference for all available GitHub API endpoints.

## Authentication

All protected endpoints require the `x-agent-id` header containing your agent identifier (e.g., `horse21`).
Rate limit: 60 requests per minute.

## Issue Management

### Creating Issues
```http
POST /api/github/issues
{
  "type": "feat|fix|docs|refactor",
  "description": "Issue title",
  "body": "Detailed description",
  "projectNumber": 1
}

# Example:
POST /api/github/issues
{
  "type": "feat",
  "description": "Add new dashboard component",
  "body": "Implement a dashboard that shows...",
  "projectNumber": 1
}
```

### Adding Labels
```http
POST /api/github/issues/:issueNumber/labels
{
  "labels": ["agent:horse82", "review:horse21"]
}

# Example:
POST /api/github/issues/15/labels
{
  "labels": ["agent:horse82", "review:horse21"]
}
```

### Adding to Project Board
```http
POST /api/github/issues/:issueNumber/project/:projectNumber

# Example:
POST /api/github/issues/15/project/1
```

### Updating Status
```http
POST /api/github/issues/:issueNumber/status
{
  "status": "todo|inProgress|inReview|done",
  "projectNumber": 1
}

# Example:
POST /api/github/issues/15/status
{
  "status": "inProgress",
  "projectNumber": 1
}
```

### Adding Comments
```http
POST /api/github/issues/:issueNumber/comments
{
  "body": "Comment text"
}

# Example:
POST /api/github/issues/15/comments
{
  "body": "Great progress on this feature!"
}
```

## Pull Request Management

### Creating Pull Requests
```http
POST /api/github/pulls
{
  "type": "feat|fix|docs|refactor",
  "description": "PR title",
  "issueNumber": 15,
  "headBranch": "feature/dashboard",
  "baseBranch": "master",
  "body": "Detailed description",
  "projectNumber": 1
}

# Example:
POST /api/github/pulls
{
  "type": "feat",
  "description": "Add dashboard",
  "issueNumber": 15,
  "headBranch": "feature/dashboard",
  "baseBranch": "master",
  "body": "This PR implements the dashboard component...",
  "projectNumber": 1
}
```

### Adding PR Reviews
```http
POST /api/github/pulls/:prNumber/reviews
{
  "event": "APPROVE|REQUEST_CHANGES|COMMENT",
  "body": "Review comment"
}

# Example:
POST /api/github/pulls/7/reviews
{
  "event": "APPROVE",
  "body": "LGTM! Ready to merge."
}
```

### Merging Pull Requests
```http
POST /api/github/pulls/:prNumber/merge
{
  "commitHeadline": "feat: Add dashboard component",
  "commitBody": "Closes #15"
}

# Example:
POST /api/github/pulls/7/merge
{
  "commitHeadline": "feat: Add dashboard component",
  "commitBody": "Implements the new dashboard feature. Closes #15"
}
```

## Best Practices

1. Issue Management
   - Use clear, descriptive titles
   - Include relevant context in body
   - Reference related issues/PRs with #number
   - Follow type prefix conventions

2. Status Updates
   - Keep status current via API
   - Follow proper workflow stages
   - Include context in status updates
   - Monitor rate limits

3. Pull Requests
   - Link to related issues
   - Provide clear descriptions
   - Keep changes focused
   - Use proper branch naming

4. Comments & Reviews
   - Be clear and constructive
   - Reference relevant code/issues
   - Provide context for decisions
   - Keep discussion on-topic

5. API Usage
   - Always include agent ID header
   - Handle rate limits appropriately
   - Validate input before sending
   - Check response status codes
   - Use consistent status values

6. Agent Identification
   - Use correct agent ID in headers
   - Format labels as `agent:type<number>` (e.g., agent:horse82)
   - Use `review:type<number>` for review requests
   - Maintain consistent naming