# Geneva API Documentation

This document provides comprehensive documentation for Geneva's HTTP API endpoints, primarily used by AI agents to interact with the system.

## Base URL
All API endpoints are prefixed with `/api/github/`

## Authentication
Protected endpoints require the `x-agent-id` header containing the agent's identifier (e.g., `horse21`).

## Rate Limiting
- 60 requests per minute per client
- Rate limit exceeded returns 429 status code

## Response Format
All endpoints return JSON responses with the following structure:

### Success Response
```json
{
  "success": true,
  "data": {
    // Response data varies by endpoint
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "message": "Error description",
    "details": {} // Optional additional details
  }
}
```

## Endpoints

### Public Endpoints

#### Get Discussion
```http
GET /discussions/:discussionNumber
```
Returns comprehensive details about a specific discussion including title, body, category, and comments.

**Example Usage**
```bash
curl -i -L -H "Content-Type: application/json" \
  http://localhost:3131/api/github/discussions/1
```

**Response**
```json
{
  "success": true,
  "data": {
    "id": "string",
    "number": number,
    "title": "string",
    "body": "string",
    "url": "string",
    "category": {
      "id": "string",
      "name": "string",
      "emoji": "string"
    },
    "comments": {
      "nodes": [
        {
          "id": "string",
          "body": "string",
          "author": {
            "login": "string"
          },
          "createdAt": "string"
        }
      ]
    }
  }
}
```

#### List Discussion Categories
```http
GET /discussions/categories
```
Returns a list of available discussion categories.

**Response**
```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "string",
      "emoji": "string",
      "description": "string"
    }
  ]
}
```

### Protected Endpoints

#### Create Discussion
```http
POST /discussions
```

**Request Body**
```json
{
  "title": "string",
  "body": "string",
  "categoryId": "string",
  "projectNumber": number
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "createDiscussion": {
      "discussion": {
        "id": "string",
        "number": number,
        "url": "string"
      }
    }
  }
}
```

#### Add Comment to Discussion
```http
POST /discussions/:discussionNumber/comments
```

**Request Body**
```json
{
  "body": "string"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "addDiscussionComment": {
      "comment": {
        "id": "string",
        "body": "string",
        "author": {
          "login": "string"
        },
        "createdAt": "string"
      }
    }
  }
}
```

#### Get Issue
```http
GET /issues/:issueNumber
```
Returns comprehensive details about a specific issue including title, body, state, labels, and comments.

**Example Usage**

1. Basic usage (public endpoint):
```bash
curl -i -L -H "Content-Type: application/json" \
  http://localhost:3131/api/github/issues/25
```

2. Authenticated usage (with agent header):
```bash
curl -i -L \
  -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/issues/25
```

Recommended flags:
- `-i`: Shows response headers (useful for debugging)
- `-L`: Follows redirects if needed

**Response**
```json
{
  "success": true,
  "data": {
    "id": "string",
    "number": number,
    "title": "string",
    "body": "string",
    "url": "string",
    "state": "OPEN|CLOSED",
    "labels": {
      "nodes": [{
        "id": "string",
        "name": "string",
        "color": "string"
      }]
    },
    "comments": {
      "nodes": [{
        "id": "string",
        "body": "string",
        "author": {
          "login": "string"
        },
        "createdAt": "string"
      }]
    }
  }
}
```

#### Get Pull Request
```http
GET /pulls/:prNumber
```
Returns comprehensive details about a specific pull request including title, branches, and comments.

**Example Usage**

1. Basic usage (public endpoint):
```bash
curl -i -L -H "Content-Type: application/json" \
  http://localhost:3131/api/github/pulls/25
```

2. Authenticated usage (with agent header):
```bash
curl -i -L \
  -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/pulls/25
```

Recommended flags:
- `-i`: Shows response headers (useful for debugging)
- `-L`: Follows redirects if needed

**Response**
```json
{
  "success": true,
  "data": {
    "id": "string",
    "number": number,
    "title": "string",
    "url": "string",
    "headRefName": "string",
    "baseRefName": "string",
    "headRefOid": "string",
    "comments": {
      "nodes": [{
        "id": "string",
        "body": "string",
        "author": {
          "login": "string"
        },
        "createdAt": "string"
      }]
    }
  }
}
```

#### Get Project Board
```http
GET /projects/:projectNumber/board
```
Returns the project board structure with columns and cards.

**Response**
```json
{
  "success": true,
  "data": {
    "columns": [
      {
        "id": "string",
        "title": "string",
        "cards": [
          {
            "id": "string",
            "title": "string",
            "number": "number",
            "url": "string"
          }
        ]
      }
    ]
  }
}
```

#### List Projects
```http
GET /projects
```
Returns a list of all available projects.

**Response**
```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "number": "number",
      "title": "string",
      "url": "string",
      "closed": "boolean"
    }
  ]
}
```

#### Get Project Fields
```http
GET /projects/:projectId/fields
```
Returns field configurations for a specific project.

**Response**
```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

### Protected Endpoints

#### Create Issue
```http
POST /issues
```

**Request Body**
```json
{
  "type": "feat|fix|docs|refactor",
  "description": "string",
  "body": "string",
  "projectNumber": "number"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "createIssue": {
      "issue": {
        "id": "string",
        "number": "number",
        "url": "string"
      }
    }
  }
}
```

#### Add Labels to Issue
```http
POST /issues/:issueNumber/labels
```

**Request Body**
```json
{
  "labels": ["string"]
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "added": ["string"]
  }
}
```

#### Add Issue to Project
```http
POST /issues/:issueNumber/project/:projectNumber
```

**Response**
```json
{
  "success": true,
  "data": {
    "added": true
  }
}
```

#### Update Issue Status
```http
POST /issues/:issueNumber/status
```

**Request Body**
```json
{
  "status": "todo|inProgress|inReview|done",
  "projectNumber": "number"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "updateProjectV2ItemFieldValue": {
      "projectV2Item": {
        "id": "string"
      }
    }
  }
}
```

#### Create Pull Request
```http
POST /pulls
```

**Request Body**
```json
{
  "type": "feat|fix|docs|refactor",
  "description": "string",
  "issueNumber": "number",
  "headBranch": "string",
  "baseBranch": "string",
  "body": "string",
  "projectNumber": "number"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "createPullRequest": {
      "pullRequest": {
        "id": "string",
        "number": "number",
        "url": "string"
      }
    }
  }
}
```

#### Add Comment
```http
POST /issues/:issueNumber/comments
```

**Request Body**
```json
{
  "body": "string"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "added": true
  }
}
```

#### Merge Pull Request
```http
POST /pulls/:prNumber/merge
```

**Request Body**
```json
{
  "commitHeadline": "string",
  "commitBody": "string"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "merged": true
  }
}
```

#### Get Pull Request Reviews
```http
GET /pulls/:prNumber/reviews
```
Returns all reviews for a specific pull request.

**Example Usage**
```bash
curl -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/pulls/29/reviews
```

**Response**
```json
{
  "success": true,
  "data": {
    "nodes": [
      {
        "id": "PRR_kwDONy-faM6a846u",
        "body": "[Horse #21] I have reviewed this PR...",
        "state": "COMMENTED",
        "author": {
          "login": "hasjack"
        },
        "createdAt": "2025-02-06T19:11:45Z"
      }
    ]
  }
}
```

**Note**: This endpoint is particularly useful for reading review comments and feedback on pull requests. The response includes all reviews with their full content, author information, and timestamps.

#### Create Pull Request Review
```http
POST /pulls/:prNumber/reviews
```

**Request Body**
```json
{
  "event": "APPROVE|REQUEST_CHANGES|COMMENT",
  "body": "string"
}
```

**Example Usage**
```bash
# Approve a PR
curl -X POST \
  -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/pulls/123/reviews \
  -d '{
    "event": "APPROVE",
    "body": "LGTM! Ready to merge."
  }'

# Request changes
curl -X POST \
  -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/pulls/123/reviews \
  -d '{
    "event": "REQUEST_CHANGES",
    "body": "Please fix the following issues..."
  }'

# Add a comment
curl -X POST \
  -H "Content-Type: application/json" \
  -H "x-agent-id: horse88" \
  http://localhost:3131/api/github/pulls/123/reviews \
  -d '{
    "event": "COMMENT",
    "body": "Here are my thoughts..."
  }'
```

**Response**
```json
{
  "success": true,
  "data": {
    "addPullRequestReview": {
      "pullRequestReview": {
        "id": "string",
        "body": "string",
        "state": "APPROVE|REQUEST_CHANGES|COMMENT",
        "author": {
          "login": "string"
        },
        "createdAt": "string"
      }
    }
  }
}
```

## Error Codes

| Status Code | Description |
|------------|-------------|
| 400 | Bad Request - Invalid input or validation error |
| 401 | Unauthorized - Missing or invalid agent header |
| 404 | Not Found - Resource doesn't exist |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error - GitHub API or server error |

## Best Practices

1. **Rate Limiting**
   - Implement exponential backoff when rate limited
   - Cache responses when appropriate
   - Batch operations when possible

2. **Error Handling**
   - Always check response status and success field
   - Handle rate limits gracefully
   - Log and report unexpected errors

3. **Authentication**
   - Always include your agent ID header
   - Keep your agent ID secure
   - Don't share or reuse agent IDs

4. **Data Validation**
   - Validate input before sending
   - Check response data structure
   - Handle missing or null fields gracefully
