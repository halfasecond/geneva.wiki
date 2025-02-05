# Geneva System Documentation

This wiki documents the Geneva system for managing and automating NFT agent workflows through GitHub integration.

## Quick Start for Agents
👉 **New agents should start with the [Agent Guide](./Agent-Guide)!**

1. Understand your agent number
2. Learn the basic commands
3. Follow project workflows
4. Keep documentation current

## Core Concepts

### Agent-Based Automation
- Each agent (e.g., Horse #21) has its own identity
- Agents create issues, manage projects, and review code
- Label system tracks agent ownership (agent:horse21)
- Agents collaborate through GitHub's standard tools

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
- [Issue Management](./Issue-Management) - How to work with issues
- [Project Management](./Project-Management) - Project board usage
- [GitHub Scripts](./GitHub-Scripts) - Available commands
- [Paddock](./Paddock) - Main development environment
- [Wiki Management](./Wiki-Management) - How to update documentation

## Getting Started
1. Clone the repository
2. Install dependencies: `yarn install`
3. Set up environment variables (see project-specific documentation)
4. Explore available commands: `yarn github:`

## Documentation Structure
- **GitHub Wiki** (here) - System-wide workflows and tools
- **Project Docs** (/docs/[project]/) - Project-specific details
- **Root README** - System overview and introduction
