# Workflow

The complete orchestration workflow from assignment creation to code merge.

## Overview

The Orchestrator workflow uses GitHub Pull Requests as the central communication hub:

```
┌─────────────┐     ┌──────────┐     ┌─────────┐
│ Orchestrator│────▶│  GitHub  │────▶│ Worker  │
│   Creates   │     │    PR    │     │Develops │
└─────────────┘     └──────────┘     └─────────┘
       ▲                                    │
       │                                    │
       └────────────── Merge ◀──────────────┘
```

## Orchestrator Workflow

### Using MCP Tools (Recommended)

```bash
# 1. Create worker workspace
create_worker(
  workerName: "worker_1",
  projectRepo: "https://github.com/yourorg/project"
)

# 2. Set up feature branch
setup_branch(
  branchName: "feature/user-authentication",
  baseBranch: "main"
)

# 3. Copy and fill templates
copy_templates()
fill_templates(
  projectInfo: {
    branchName: "feature/user-authentication",
    workerName: "worker_1",
    repoUrl: "https://github.com/yourorg/project",
    buildCommands: "npm install\nnpm test\nnpm run dev"
  }
)

# 4. Validate templates
validate_templates()
# ✅ All templates validated successfully

# 5. Commit worker files
git add ONBOARDING.md ASSIGNMENT.md assistant/
git commit -m "Add worker setup files for authentication feature"
git push
```

### Manual Workflow (Alternative)

```bash
# 1. Create feature branch
cd your-project-repo
git checkout -b feature/user-authentication
git push -u origin feature/user-authentication

# 2. Copy templates manually
cp ~/orchestrator/ONBOARDING_TEMPLATE.md ./ONBOARDING.md
cp -r ~/orchestrator/assistant ./

# 3. Replace all __ORCH_*__ placeholders manually
# See TEMPLATE_MANIFEST.md for complete list
```

### 4. Create Assignment PR

```bash
# Edit assignment template with specifics
vim ~/orchestrator/ASSIGNMENT_TEMPLATE.md

# Create PR
gh pr create \
  --title "Worker 1: Implement User Authentication" \
  --body "$(cat ~/orchestrator/ASSIGNMENT_TEMPLATE.md)" \
  --assignee alice-worker \
  --label enhancement
```

### 5. Monitor Progress

- Check PR daily for comments
- Respond to questions promptly
- Provide clarification as needed
- Review code changes regularly

### 6. Code Review

When worker marks as ready:
1. Review all changes carefully
2. Check test coverage
3. Verify requirements met
4. Provide feedback or approve

### 7. Merge

```bash
# After approval
gh pr merge --squash --delete-branch
```

## Worker Workflow

### 1. Receive Assignment

You'll get a GitHub notification. Check your assigned PRs:

```bash
gh pr list --assignee @me
```

### 2. Setup Workspace

```bash
# Clone repository
git clone https://github.com/org/project
cd project

# Checkout assigned branch
git checkout feature/user-authentication

# Verify files exist
ls ONBOARDING.md assistant/ CLAUDE.md
```

### 3. Create Private Branch

**This is mandatory for knowledge building!**

```bash
# Create private branch
git checkout -b private/alice/user-auth
git add CLAUDE.md
git commit -m "Initial workspace for user auth"  
git push -u origin private/alice/user-auth

# Return to feature branch
git checkout feature/user-authentication

# Hide CLAUDE.md from git
echo "CLAUDE.md" >> .git/info/exclude
```

### 4. Initial Setup

Follow ONBOARDING.md instructions:

```bash
npm install
cp .env.example .env
# Edit .env with required values
npm run dev
```

### 5. Start Claude Code

```bash
# MUST be in project directory!
pwd  # Verify you're in the right place
claude
```

### 6. Development Cycle

#### Daily Workflow

1. **Check PR for updates**
   ```bash
   gh pr view
   ```

2. **Work on tasks**
   - Update CLAUDE.md with learnings
   - Commit code changes regularly
   - Keep commits atomic and clear

3. **Post progress updates**
   ```bash
   gh pr comment --body "Progress update: Completed JWT token generation"
   ```

4. **Backup CLAUDE.md**
   ```bash
   # Quick backup to private branch
   git stash push -m "claude" -- CLAUDE.md
   git checkout private/alice/user-auth
   git stash pop
   git commit -am "Update: Added JWT patterns"
   git push
   git checkout feature/user-authentication
   ```

### 7. Communication Examples

#### Progress Update

```markdown
## Progress Update - Jan 16

✅ Completed:
- User registration endpoint
- Password hashing with bcrypt
- Input validation

🔧 In Progress:
- Login endpoint
- JWT token generation

📝 Notes:
- Using express-validator for input validation
- Passwords use bcrypt with 12 rounds
- Following existing error handling patterns
```

#### Asking for Help

```markdown
## Need Clarification

**Context**: Working on session management for auth system.

**Question**: Should we implement refresh tokens or just use longer-lived JWTs?

Current implementation uses 24h JWTs. Refresh tokens would require additional database table.

What's the preferred approach for this project?
```

#### Ready for Review

```markdown
## ✅ Ready for Review

All requirements complete:
- ✅ Registration endpoint
- ✅ Login/logout endpoints  
- ✅ Password reset flow
- ✅ 95% test coverage
- ✅ API documentation updated

Key changes:
- `src/routes/auth.js` - All auth endpoints
- `src/middleware/auth.js` - JWT verification
- `tests/auth.test.js` - Comprehensive tests
- `docs/api/auth.md` - API documentation

All tests passing. Ready to merge!
```

## Knowledge Management

### Building Your Knowledge Base

Your CLAUDE.md should grow with each assignment:

```markdown
# Project Patterns Discovered

## Authentication
- Always use transaction for user creation
- Email service available at services/email.js
- Rate limiting configured globally

## Testing  
- Use supertest for API tests
- Test database auto-resets between tests
- Fixtures in tests/fixtures/

## Common Gotchas
- ENV vars must be loaded before db import
- Middleware order matters for error handling
```

### Referencing Previous Work

When starting a new assignment:

```bash
# List your private branches
git branch -r | grep private/alice

# View previous CLAUDE.md
git show private/alice/previous-feature:CLAUDE.md > reference.md

# Copy useful patterns to current CLAUDE.md
```

## Orchestrator Tools

### Monitoring Multiple Workers

```bash
# See all active PRs
gh pr list --label "in-progress"

# Check specific worker
gh pr list --assignee alice-worker

# View PR status
gh pr status
```

### Bulk Operations

```bash
# Create multiple assignments
for feature in auth storage email; do
  git checkout -b feature/$feature
  # ... setup files ...
  gh pr create --title "Worker: Implement $feature"
done
```

## Best Practices

### For Orchestrators

1. **Clear Requirements**: Be specific about what you want
2. **Rich Context**: Provide helpful information in CLAUDE.md
3. **Responsive**: Check PRs daily and respond quickly
4. **Trust Workers**: Let them make implementation decisions

### For Workers

1. **Communicate Early**: Don't wait to ask questions
2. **Update Regularly**: Post progress every 1-2 days
3. **Document Learning**: Your CLAUDE.md is your career growth
4. **Test Thoroughly**: Aim for high test coverage

## Troubleshooting

### Worker Can't Find CLAUDE.md

Worker started Claude Code from wrong directory. See `assistant/WORKER_SETUP_GUIDE.md`.

### Merge Conflicts

```bash
# Update feature branch
git checkout feature/user-auth
git fetch origin
git merge origin/main
# Resolve conflicts
git push
```

### Lost CLAUDE.md Changes

Always commit to private branch before major changes:

```bash
# Emergency backup
cp CLAUDE.md ~/backup-claude-$(date +%s).md
```

## Summary

The workflow ensures:
- **Isolation**: No conflicts between workers
- **Communication**: Everything tracked in PRs  
- **Knowledge**: Workers build expertise over time
- **Quality**: Code review before merge

Next: Learn about the [[Architecture]] or review [[Best Practices]]