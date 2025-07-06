# Best Practices

Proven patterns and recommendations for effective orchestration.

## Quick Reference

### For Orchestrators
- ✅ Provide clear, measurable requirements
- ✅ Include rich context in CLAUDE.md
- ✅ Respond to worker questions within 24 hours
- ✅ Break large features into 3-5 day chunks
- ❌ Don't create vague assignments
- ❌ Don't assume domain knowledge
- ❌ Don't skip code review

### For Workers  
- ✅ Update CLAUDE.md continuously
- ✅ Backup to private branch daily
- ✅ Communicate progress every 1-2 days
- ✅ Ask questions early
- ❌ Don't commit CLAUDE.md to feature branch
- ❌ Don't wait when blocked
- ❌ Don't skip tests

## Orchestrator Best Practices

### Creating Effective Assignments

#### 1. Clear Requirements

**❌ Bad:**
```markdown
Implement user authentication for the app.
```

**✅ Good:**
```markdown
## Requirements
- POST /auth/register - Create new user account
  - Validate email format
  - Password minimum 8 characters
  - Return JWT token on success
- POST /auth/login - Authenticate existing user
  - Rate limit: 5 attempts per minute
  - Return JWT token on success
- GET /auth/profile - Get current user (requires auth)
  - Return user object without password
  
## Success Criteria
- [ ] All endpoints return correct status codes
- [ ] 90%+ test coverage on auth code
- [ ] Passwords hashed with bcrypt (min 10 rounds)
- [ ] API documentation updated
```

#### 2. Rich Context in CLAUDE.md

**❌ Bad:**
```markdown
# Worker CLAUDE.md

Build auth system.
```

**✅ Good:**
```markdown
# Worker CLAUDE.md - Authentication Feature

## Project Context

We're building a REST API with:
- Express.js + TypeScript
- PostgreSQL with Prisma ORM
- JWT for stateless auth

## Existing Patterns

### Error Handling
```typescript
// All errors should use our custom AppError
throw new AppError('Invalid credentials', 401);
```

### Database Access
```typescript
// Always use transactions for multi-table operations
await prisma.$transaction(async (tx) => {
  // operations here
});
```

### Current User Model
```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  password  String
  createdAt DateTime @default(now())
  profile   Profile?
}
```

## Testing Approach
- Jest + Supertest for API tests
- Test database auto-resets between tests
- Use factories from tests/factories/
```

#### 3. Responsive Communication

Set expectations and follow through:

```markdown
## Communication Commitment

I'll check this PR daily and respond within:
- Questions: 24 hours
- Code review: 48 hours
- Blockers: Same day if critical

Ping me on Slack for urgent issues: @orchestrator
```

### Managing Multiple Workers

#### 1. Prevent Overlap

Map out dependencies clearly:

```
Feature A: User Authentication (Alice)
  └── Blocks: Nothing
  
Feature B: User Profiles (Bob)  
  └── Blocks: Needs auth middleware from A
  
Feature C: Admin Panel (Carol)
  └── Blocks: Needs both A and B
```

#### 2. Stagger Assignments

Don't start everyone at once:

```
Week 1: Alice starts auth
Week 2: Bob starts profiles, Alice finishing auth  
Week 3: Carol starts admin, Alice done, Bob finishing
Week 4: Integration and review
```

#### 3. Knowledge Sharing

Extract and share patterns:

```bash
# Weekly knowledge synthesis
git show private/alice/auth:CLAUDE.md > alice-learnings.md
git show private/bob/profiles:CLAUDE.md > bob-learnings.md

# Create shared patterns doc
cat > docs/discovered-patterns.md << EOF
# Patterns Discovered by Workers

## From Alice (Auth Feature)
- Always validate JWT in middleware, not routes
- Use httpOnly cookies for refresh tokens

## From Bob (Profiles)  
- Prisma includes are slow, use select for performance
- Profile images should go through CDN
EOF
```

## Worker Best Practices

### Knowledge Management

#### 1. Structure Your CLAUDE.md

Organize for quick reference:

```markdown
# Worker CLAUDE.md - [Feature Name]

## Quick Reference
Commonly needed commands and patterns for easy copy/paste

## Project Understanding
What I've learned about the codebase architecture

## Feature Progress
- [x] Implemented basic auth endpoints
- [x] Added password hashing
- [ ] Email verification flow

## Discovered Patterns
### Pattern: Error Handling
All errors go through errorMiddleware.ts
Example: throw new AppError('message', statusCode)

### Pattern: Testing
Always use withAuth() helper for authenticated tests

## Debugging Notes
### Issue: Tests fail with "connection refused"
Solution: Run docker-compose up -d postgres first

## Code Snippets
### Reusable JWT Verification
[paste working code here]

## Questions Answered
Q: Should we use sessions or JWT?
A: JWT, stateless is required for scaling

## Future Improvements
- Consider refresh token rotation
- Add OAuth providers
```

#### 2. Regular Backups

Create a backup routine:

```bash
# Add to your daily workflow
alias backup-claude='
  git stash push -m "claude" -- CLAUDE.md &&
  git checkout private/$(git config user.name)/$(git branch --show-current) &&
  git stash pop &&
  git commit -am "Backup: $(date +%Y-%m-%d)" &&
  git push &&
  git checkout -
'
```

#### 3. Cross-Assignment Learning

Before starting new work:

```bash
# Review your previous work
git log --oneline private/yourname/

# Extract useful patterns
git show private/yourname/previous:CLAUDE.md | grep -A5 "Pattern:"

# Start with accumulated knowledge
cat > CLAUDE.md << EOF
# Worker CLAUDE.md - New Feature

## Patterns from Previous Work
[paste relevant patterns]

## New Feature Context
[start fresh from here]
EOF
```

### Communication Excellence

#### 1. Progress Updates

Include metrics and blockers:

```markdown
## Progress Update - Jan 17

### Completed (6/10 tasks)
✅ User registration endpoint  
✅ Password hashing with bcrypt
✅ JWT token generation
✅ Login endpoint
✅ Refresh token logic
✅ Logout endpoint

### In Progress
🔧 Email verification flow (50% done)
🔧 Password reset flow (just started)

### Blocked
🚫 Need SMTP credentials for email testing

### Metrics
- Test Coverage: 87%
- Endpoints: 6/8 complete
- Est. Completion: Jan 19 (if unblocked)

### Today's Focus
Finishing email verification, starting password reset
```

#### 2. Asking Good Questions

Provide context and show effort:

**❌ Bad:**
```
How do I handle errors?
```

**✅ Good:**
```markdown
## Question: Error Handling Approach

**Context:** Implementing password reset endpoint

**Current Approach:**
```javascript
try {
  const user = await findUserByEmail(email);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
} catch (error) {
  return res.status(500).json({ error: 'Server error' });
}
```

**Question:** Should I:
1. Use the AppError class I found in utils/errors.ts?
2. Let errors bubble up to errorMiddleware.ts?
3. Handle explicitly in each route?

I noticed auth.ts uses approach #2, but older routes use #3.
```

### Code Quality

#### 1. Consistent Style

Match existing patterns:

```javascript
// If project uses async/await
❌ Bad: .then().catch()
✅ Good: async/await with try/catch

// If project uses named exports
❌ Bad: export default
✅ Good: export { functionName }
```

#### 2. Comprehensive Tests

Test edge cases:

```javascript
describe('POST /auth/register', () => {
  it('creates user with valid data');
  it('hashes password before storing');
  it('returns JWT token');
  it('validates email format');
  it('rejects duplicate emails');
  it('requires minimum password length');
  it('handles database errors gracefully');
  it('rate limits registration attempts');
});
```

#### 3. Documentation

Update as you go:

```markdown
# API Documentation

## POST /auth/register

Creates a new user account.

### Request
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

### Response (201)
```json
{
  "token": "eyJhbGc...",
  "user": {
    "id": "clh3p...",
    "email": "user@example.com"
  }
}
```

### Errors
- 400: Invalid email format or password too short
- 409: Email already registered
- 429: Too many requests
```

## Common Pitfalls

### For Orchestrators

#### 1. Unclear Requirements
**Problem:** Worker spends time clarifying instead of coding
**Solution:** Include acceptance criteria and examples

#### 2. Missing Context  
**Problem:** Worker makes incorrect assumptions
**Solution:** Rich CLAUDE.md with project patterns

#### 3. Slow Responses
**Problem:** Worker blocked waiting for answers
**Solution:** Daily PR checks, clear response times

### For Workers

#### 1. Lost Knowledge
**Problem:** Computer crash loses CLAUDE.md changes
**Solution:** Backup to private branch frequently

#### 2. Context Confusion
**Problem:** Claude Code loads wrong CLAUDE.md
**Solution:** Always start from project directory

#### 3. Accidental Commits
**Problem:** CLAUDE.md committed to feature branch
**Solution:** Add to .git/info/exclude immediately

## Success Metrics

### Orchestrator Metrics

Track these to improve:

```
Assignment Clarity Score = Questions Asked / Tasks Assigned
Response Time = Average hours to answer questions  
Completion Rate = Features Merged / Features Assigned
Quality Score = Bugs Found Post-Merge / Features Merged
```

### Worker Metrics

Measure growth:

```
Knowledge Growth = Lines in CLAUDE.md over time
Velocity = Story points completed / time
Quality = Test coverage + Code review feedback
Independence = Questions asked / tasks completed
```

## Templates

### Daily Standup Template

```markdown
## Standup - [Date]

**Yesterday:** Completed JWT refresh token logic

**Today:** Working on email verification flow

**Blockers:** Need SMTP credentials for testing

**Questions:** None currently
```

### PR Ready Template

```markdown
## ✅ Ready for Review

### Checklist
- [x] All requirements implemented
- [x] Tests written and passing (92% coverage)
- [x] Documentation updated
- [x] No linting errors
- [x] Manually tested all endpoints

### Key Changes
- `src/routes/auth.ts` - All auth endpoints
- `src/middleware/auth.ts` - JWT verification  
- `src/services/email.ts` - Email service
- `tests/auth.test.ts` - Comprehensive tests

### Notes for Reviewer
- Used bcrypt rounds=12 for better security
- Refresh tokens expire after 30 days
- Rate limiting set to 5 attempts/minute

Ready to merge! 🚀
```

## Conclusion

Success comes from:
- **Clear Communication** - Both directions
- **Continuous Learning** - Build knowledge systematically  
- **Quality Focus** - Tests, reviews, documentation
- **Responsive Collaboration** - Don't let anyone stay blocked

The goal is building an efficient, knowledgeable team that delivers quality code consistently.

Next: See [[Examples]] or return to [[Home]]