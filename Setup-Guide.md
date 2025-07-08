# Setup Guide

This guide walks you through setting up Orchestrator for your project.

## Prerequisites

- Git installed and configured
- GitHub CLI (`gh`) installed and authenticated  
- Access to Claude Code
- Node.js (for MCP server)
- A project repository to orchestrate

## Step 1: Create Your Orchestrator

### Use the Template

1. Go to [github.com/mboros1/orchestrator](https://github.com/mboros1/orchestrator)
2. Click "Use this template"
3. Name your repository `[project-name]-orchestrator`
4. Clone your new repository:

```bash
git clone https://github.com/yourusername/my-project-orchestrator
cd my-project-orchestrator
```

## Step 2: Customize Core Files

### Update CLAUDE.md

Edit `CLAUDE.md` to add your project-specific information:

```markdown
## Project Context: [Your Project Name]

### Project Overview
[Description of your project]

### Architecture Goals  
[Your technical goals]

### Development Standards
[Your coding standards]
```

### Update template_README.md

Fill in the template with your project details:
- Project name and description
- Technology stack
- Development commands
- Testing approach

## Step 3: Set Up MCP Server (Recommended)

The MCP server provides specialized tools for efficient worker management:

```bash
cd mcp-server
npm install
npm run build
cd ..
```

## Step 4: Configure Templates

### Template System v1.2
All templates use `__ORCH_*__` placeholders that are automatically filled:
- `__ORCH_BRANCH_NAME__` - Feature branch name
- `__ORCH_WORKER_NAME__` - Worker identifier  
- `__ORCH_PR_URL__` - Pull request URL
- See `TEMPLATE_MANIFEST.md` for complete list

### ASSIGNMENT_TEMPLATE.md
Add sections specific to your workflow:
- Required test coverage
- Documentation standards
- Performance requirements
- Security considerations

### ONBOARDING_TEMPLATE.md  
Update placeholders:
- `__ORCH_BUILD_COMMANDS__` - Your project's build/test commands
- Add custom sections at `<!-- ORCHESTRATOR:APPEND:* -->` markers

### template_CLAUDE.md
Customize the starter knowledge base:
- Add project-specific context
- Include architectural patterns
- Note important conventions

## Step 5: Launch Orchestrator

### With MCP Tools (Recommended)
```bash
claude --mcp-config mcp-config.json
```

### Without MCP Tools
```bash
claude
```

## Step 6: Initialize First Worker

### Using MCP Tools
The orchestrator will use:
1. `create_worker` - Set up workspace and clone project
2. `setup_branch` - Create feature branch
3. `copy_templates` - Copy templates to worker
4. `fill_templates` - Automatically fill placeholders
5. `validate_templates` - Ensure no missing placeholders

### Manual Setup
```bash
# Create workspace directory
mkdir -p project_workspace/worker_1

# Clone your project repository
cd project_workspace/worker_1
git clone https://github.com/yourusername/your-project
cd your-project

# Copy and customize the README
cp ../../../template_README.md README.md
# Edit README.md with your project details
```

## Step 5: Create First Assignment

### Create Feature Branch

In your project repository:

```bash
git checkout -b feature/initial-setup
git push -u origin feature/initial-setup
```

### Prepare Worker Files

```bash
# Copy templates to branch
cp ~/orchestrator/ONBOARDING_TEMPLATE.md ./ONBOARDING.md
cp -r ~/orchestrator/assistant ./
cp ~/orchestrator/template_CLAUDE.md ./CLAUDE.md

# Edit ONBOARDING.md - fill in:
# - Branch name (feature/initial-setup)
# - Repository URL
# - Setup commands
# - Any project context

# Edit CLAUDE.md - add:
# - Project overview
# - Task-specific context
# - Helpful patterns

# Commit files
git add ONBOARDING.md assistant/ CLAUDE.md
git commit -m "Add worker setup files"
git push
```

### Create Pull Request

```bash
# Fill in assignment template first
# Then create PR
gh pr create \
  --title "Worker 1: Initial Project Setup" \
  --body "$(cat ~/orchestrator/ASSIGNMENT_TEMPLATE.md)" \
  --assignee worker-github-username
```

## Configuration Options

### Environment Variables

You can set defaults in your shell:

```bash
export ORCHESTRATOR_PATH=~/my-project-orchestrator
export PROJECT_REPO=https://github.com/org/project
```

### Git Aliases

Make common operations easier:

```bash
# Add to ~/.gitconfig
[alias]
    new-worker = "!f() { git checkout -b feature/$1 && git push -u origin feature/$1; }; f"
    worker-pr = "!gh pr create --assignee $1 --title \"Worker: $2\""
```

### Multiple Projects

If orchestrating multiple projects:

```
orchestrators/
├── project-a-orchestrator/
├── project-b-orchestrator/
└── shared-templates/
```

## Verification Checklist

Before creating assignments:

- [ ] CLAUDE.md updated with project context
- [ ] Templates customized for your workflow
- [ ] Worker workspace directory created
- [ ] Project repository accessible
- [ ] GitHub CLI authenticated

## Common Issues

### Permission Denied

If workers can't push to the repository:
1. Add them as collaborators
2. Or use fork-and-PR workflow

### Context Confusion

If Claude Code loads wrong CLAUDE.md:
1. Verify starting directory
2. Check for CLAUDE.md in parent directories
3. See `assistant/WORKER_SETUP_GUIDE.md`

### Template Not Found

Keep your orchestrator path consistent:
```bash
# In your .bashrc or .zshrc
export ORCHESTRATOR_HOME=~/my-orchestrator
alias orch="cd $ORCHESTRATOR_HOME"
```

## Next Steps

- Read the [[Workflow]] guide to understand the full process
- Review [[Best Practices]] for effective orchestration
- Create your first worker assignment!

## Quick Reference

```bash
# Orchestrator workflow
cd project-repo
git checkout -b feature/new-feature
# Copy and customize templates
# Commit and push
gh pr create --assignee worker

# Worker workflow  
git clone project-repo
git checkout feature/new-feature
# Customize CLAUDE.md locally
# Create private branch for backup
# Start working!
```