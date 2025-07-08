# Orchestrator Wiki

Welcome to the Orchestrator wiki! This template creates an AI Orchestrator - a Claude Code instance that manages multiple AI workers to build your software projects.

## Quick Links

* [[Setup Guide]] - Get started with your own orchestrator
* [[Workflow]] - Understand the PR-based workflow  
* [[Architecture]] - Technical details and design decisions
* [[Best Practices]] - Tips for effective orchestration
* [[Examples]] - Real-world usage examples

## What is Orchestrator?

Orchestrator provides a structured approach to managing multiple AI workers on a single codebase. It enables:

- **Parallel Development** - Multiple Claude Code instances working simultaneously
- **Branch Isolation** - Each worker on their own feature branch
- **PR-Based Communication** - All coordination through GitHub Pull Requests
- **Knowledge Persistence** - Workers build expertise over time

## Key Features

### 🔀 Multi-Instance Coordination
Manage multiple Claude Code instances working on different features simultaneously without conflicts.

### 📋 PR-Based Workflow
All communication happens through GitHub Pull Requests, providing clear audit trails and notifications.

### 🧠 Knowledge Building
Workers maintain private branches with their CLAUDE.md files, accumulating expertise across assignments.

### ✅ Automated Template System
Version 1.2 templates with automatic validation and filling of placeholders to prevent setup errors.

### 🛠️ MCP Tools
Seven specialized tools for efficient worker management:
- Worker creation and setup
- Template validation and customization
- Private branch management
- Communication mode switching

### 💬 Communication Modes
- **Sharp Mode** - Direct feedback and critical thinking for conversations
- **Absolute Mode** - Formal writing for documentation, PRs, and issues

## Getting Started

1. **[Use this template](https://github.com/mboros1/orchestrator)** to create your orchestrator repository
2. Clone your new repository
3. Follow the [[Setup Guide]] to configure for your project
4. Create your first worker assignment

## How It Works

```
Orchestrator creates branch → Assigns work via PR → Worker develops → Knowledge persists → Code merges
```

Each worker:
- Receives assignments through PR notifications
- Works in isolated feature branches
- Maintains their own CLAUDE.md for context
- Backs up knowledge to private branches
- Communicates progress through PR comments

## Use Cases

- **Large Feature Development** - Break down complex features across workers
- **Parallel Bug Fixing** - Assign different bugs to different workers  
- **Documentation Updates** - Coordinate documentation efforts
- **Refactoring Projects** - Systematic codebase improvements

## Repository Structure

```
orchestrator/
├── assistant/                  # Claude Code behavioral modes
├── templates/                  # Customizable templates
├── docs/                      # GitHub Pages documentation
└── wiki/                      # This wiki (as submodule)
```

## Next Steps

- Read the [[Setup Guide]] to configure Orchestrator for your project
- Review [[Best Practices]] for tips on effective orchestration
- Check out [[Examples]] to see Orchestrator in action