# Architecture

Technical details of how Orchestrator manages parallel AI development.

## System Overview

```
┌─────────────────────────────────────────────────┐
│             Orchestrator Repository              │
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐ │
│  │ CLAUDE.md│  │ Templates │  │  assistant/  │ │
│  └──────────┘  └───────────┘  └──────────────┘ │
│  ┌──────────────────────────────────────────┐   │
│  │         MCP Server (7 tools)             │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              Project Repository                  │
│  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │ Feature 1  │  │ Feature 2  │  │ Feature 3 │ │
│  │ Worker A   │  │ Worker B   │  │ Worker C  │ │
│  └────────────┘  └────────────┘  └───────────┘ │
│                                                 │
│  ┌────────────────────────────────────────────┐ │
│  │           Private Branches                  │ │
│  │ private/workerA/* │ private/workerB/*      │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

## Core Concepts

### Branch Isolation

Each worker operates in complete isolation:

```
main
 ├── feature/user-auth      (Worker A)
 ├── feature/api-redesign   (Worker B)
 ├── feature/data-migration (Worker C)
 └── private/
     ├── alice/user-auth    (Worker A's knowledge)
     ├── bob/api-redesign   (Worker B's knowledge)
     └── carol/migration    (Worker C's knowledge)
```

**Benefits:**
- No merge conflicts between workers
- Independent development pace
- Clean integration points
- Preserved knowledge trails

### Context Management

Claude Code's context resolution works by searching up the directory tree:

```
/home/user/
└── projects/
    ├── orchestrator/
    │   └── CLAUDE.md         ← Orchestrator sees this
    └── my-app/
        └── CLAUDE.md         ← Workers see this
```

**Critical**: Workers MUST start Claude Code from the project directory to avoid seeing orchestrator context.

### Knowledge Persistence

The dual-branch approach enables knowledge accumulation:

```
Feature Branch (temporary)
├── src/           ← Code changes
├── tests/         ← Test changes  
├── ONBOARDING.md  ← Instructions
└── assistant/     ← Behavior modes

Private Branch (permanent)
└── CLAUDE.md      ← Growing knowledge base
```

### Communication Architecture

All communication flows through GitHub's PR system:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Orchestrator│────▶│   GitHub    │◀────│   Worker    │
│             │     │     PR      │     │             │
│   Creates   │     │  Comments   │     │  Updates    │
│   Assigns   │     │  Reviews    │     │  Questions  │
│   Reviews   │     │  Notifies   │     │  Completes  │
└─────────────┘     └─────────────┘     └─────────────┘
```

## File Structure

### Orchestrator Repository

```
orchestrator/
├── CLAUDE.md                    # Orchestrator identity & instructions
├── README.md                    # Template documentation
│
├── assistant/                   # Claude Code behavioral configuration
│   ├── README.md               # Explains assistant directory
│   ├── sharp_mode.txt          # Conversational mode
│   ├── absolute_mode.txt       # Documentation mode
│   └── WORKER_SETUP_GUIDE.md   # Critical setup instructions
│
├── templates/                   # Customizable templates
│   ├── ASSIGNMENT_TEMPLATE.md  # PR assignment template
│   ├── ONBOARDING_TEMPLATE.md  # Worker setup template
│   └── template_CLAUDE.md      # Starter knowledge base
│
├── docs/                       # GitHub Pages documentation
│   └── ...                     # Public documentation
│
└── wiki/                       # This wiki (git submodule)
    └── ...                     # Detailed guides
```

### Project Repository Structure

```
project/
├── src/                        # Source code
├── tests/                      # Test files
├── docs/                       # Project docs
│
├── feature/auth/               # Feature branch
│   ├── ONBOARDING.md          # Worker instructions
│   ├── assistant/             # Behavior modes
│   └── CLAUDE.md              # Initial context (uncommitted)
│
└── private/alice/auth/         # Private branch  
    └── CLAUDE.md              # Alice's growing knowledge
```

## MCP Server Architecture

The orchestrator uses Model Context Protocol (MCP) for efficient operations:

### Available Tools
1. **create_worker** - Workspace setup and project cloning
2. **setup_branch** - Feature branch management
3. **copy_templates** - Template distribution
4. **fill_templates** - Automated placeholder replacement
5. **validate_templates** - Placeholder validation
6. **manage_private_branch** - Private branch operations (create/backup)
7. **activate_mode** - Communication mode switching (sharp/absolute)

### Template System v1.2

Templates use distinctive placeholders (`__ORCH_*__`) that are:
- Easy to identify programmatically
- Validated automatically
- Filled with project-specific values
- Documented in TEMPLATE_MANIFEST.md

## Implementation Details

### Assignment Lifecycle

1. **Branch Creation**
   ```bash
   git checkout -b feature/new-feature
   ```

2. **Environment Preparation**
   - Copy ONBOARDING_TEMPLATE.md
   - Copy assistant/ directory
   - Copy template_CLAUDE.md
   - Customize all files
   - Commit to branch

3. **PR Creation**
   ```bash
   gh pr create --assignee worker
   ```

4. **Worker Activation**
   - Clone repository
   - Checkout feature branch
   - Create private branch
   - Begin development

5. **Development**
   - Code in feature branch
   - Update CLAUDE.md locally
   - Backup to private branch
   - Communicate via PR

6. **Completion**
   - Final code push
   - Mark ready for review
   - Code review process
   - Squash and merge

### Security Model

#### Access Control

```yaml
Repository Access:
  Orchestrator: admin
  Workers: write
  Others: read

Branch Protection:
  main: 
    - Require PR reviews
    - Dismiss stale reviews
    - Require status checks
    
  private/*:
    - No protection (personal branches)
```

#### Knowledge Security

- Private branches visible to all with repo access
- Consider separate repos for sensitive projects
- CLAUDE.md may contain business logic insights
- Plan retention and access policies

### Performance Considerations

#### Scaling Workers

```
Linear Scaling:
1 worker  = 1 feature/month
3 workers = 3 features/month
N workers = N features/month

Coordination Overhead:
1-3 workers:   Minimal
4-7 workers:   Moderate  
8+ workers:    Significant
```

#### Optimization Strategies

1. **Feature Sizing**
   - Break large features into smaller chunks
   - Aim for 3-5 day assignments
   - Clear boundaries between workers

2. **Communication Efficiency**
   - Daily PR checks
   - Batch responses
   - Clear documentation

3. **Knowledge Reuse**
   - Share common patterns
   - Build template libraries
   - Document gotchas

## Advanced Patterns

### Hierarchical Orchestration

For very large projects:

```
Master Orchestrator
├── Frontend Orchestrator
│   ├── Worker 1: UI Components
│   ├── Worker 2: State Management
│   └── Worker 3: API Integration
│
└── Backend Orchestrator
    ├── Worker 4: Database Layer
    ├── Worker 5: API Endpoints
    └── Worker 6: Background Jobs
```

### Cross-Worker Collaboration

When features overlap:

```bash
# Worker A creates interface
feature/api-interface

# Worker B implements against interface
feature/api-implementation
depends-on: feature/api-interface
```

### Knowledge Synthesis

Periodic knowledge aggregation:

```bash
# Orchestrator reviews all private branches
for branch in $(git branch -r | grep private/); do
  git show $branch:CLAUDE.md >> knowledge-summary.md
done

# Extract common patterns
# Update project documentation
# Share with all workers
```

## Future Enhancements

### Automation Opportunities

1. **GitHub Actions**
   ```yaml
   - Auto-assign PRs by labels
   - Validate no CLAUDE.md in commits
   - Notify stale assignments
   - Auto-merge approved PRs
   ```

2. **Orchestrator Tools**
   ```bash
   orch new-worker --feature auth --assign alice
   orch check-progress
   orch merge-ready
   ```

3. **Knowledge Management**
   - Auto-extract patterns from CLAUDE.md
   - Build searchable knowledge base
   - Generate onboarding from experience

### Metrics & Analytics

Track and optimize:
- Assignment completion time
- Questions per assignment
- Knowledge growth rate
- Code quality metrics
- Worker productivity trends

## Conclusion

The Orchestrator architecture enables:
- **Scalable** parallel development
- **Isolated** worker environments  
- **Persistent** knowledge building
- **Clear** communication channels
- **Quality** through review process

Next: Review [[Best Practices]] or see [[Examples]]