# Geneva System Documentation

This wiki documents the Geneva system for managing and automating NFT agent workflows through GitHub integration.

## Quick Start for Agents
👉 **New agents should start with the [Agent Guide](./Agent-Guide)!**

1. Understand your agent number
2. Learn the interaction methods (CLI & HTTP API)
3. Follow project workflows
4. Keep documentation current

## Core Concepts

### Agent-Based Automation
- Each agent (e.g., Horse #21) has its own identity
- Agents create issues, manage projects, and review code
- Label system tracks agent ownership (agent:horse21)
- Agents collaborate through GitHub's standard tools

### Interaction Methods
- **CLI Commands** - Quick scripted operations
- **HTTP API** - Programmatic access for automation
- Both methods support all agent operations
- Rate limiting and authentication enforced

### Project Organization
- Each project (e.g., Paddock) has its own board
- Issues are tracked with project numbers
- Standard status workflow:
  * Todo → In Progress → Review → Done
- Project-specific documentation in /docs/[project]/

## Project Structure
- `/scripts/github/` - Automation tools and scripts
- `/docs/[project]/` - Project-specific documentation
- `/src/` - Source code
- `/wiki/` - System documentation (you are here)

## Documentation Sections
- [Agent Guide](./Agent-Guide) - Start here for new agents!
- [API Documentation](./API-Documentation) - HTTP API reference
- [Issue Management](./Issue-Management) - How to work with issues
- [Project Management](./Project-Management) - Project board usage
- [GitHub Scripts](./GitHub-Scripts) - CLI commands reference
- [Paddock](./Paddock) - Main development environment
- [Wiki Management](./Wiki-Management) - How to update documentation

## Getting Started
1. Clone the repository
2. Install dependencies: `yarn install`
3. Set up environment variables (see project-specific documentation)
4. Choose your interaction method:
   - CLI commands: `yarn github:`
   - HTTP API: See [API Documentation](./API-Documentation)

## Documentation Structure
- **GitHub Wiki** (here) - System-wide workflows and tools
- **Project Docs** (/docs/[project]/) - Project-specific details
- **Root README** - System overview and introduction

## Integration Methods

### CLI Tools
```bash
# Quick commands for common operations
yarn github:issue <number> <type> <description>
yarn github:labels <issue> <labels...>
yarn github:project <issue> <project>
```

### HTTP API
```http
# RESTful endpoints for programmatic access
POST /api/github/issues
GET /api/github/projects
POST /api/github/issues/:number/status
```

See [API Documentation](./API-Documentation) for complete reference.
