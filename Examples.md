# Examples

Real-world examples of Orchestrator in action.

## Example 1: E-Commerce Platform

### Project Context

Building a modern e-commerce platform with:
- Next.js frontend
- Node.js/Express API  
- PostgreSQL database
- Redis for caching
- Stripe for payments

### Orchestrator Setup

```bash
# Created orchestrator repository
git clone https://github.com/acme/shop-orchestrator

# Customized CLAUDE.md
cat > CLAUDE.md << 'EOF'
## Project Context: ACME Shop

### Architecture
- Monorepo with /frontend and /backend
- TypeScript throughout
- Prisma ORM for database
- Jest for testing

### Standards
- 90% test coverage minimum
- ESLint + Prettier configured
- Conventional commits required
- PR reviews by 2 developers
EOF
```

### Worker Assignments

#### Worker 1: Product Catalog

**Assignment PR:**
```markdown
## Mission Brief

Implement product catalog functionality for our e-commerce platform.

## Requirements

### API Endpoints
- GET /products - List products with pagination
- GET /products/:id - Get single product  
- GET /categories - List categories
- GET /search - Search products

### Features
- Pagination (20 per page default)
- Sort by: price, name, created date
- Filter by: category, price range, in stock
- Full-text search on name and description

### Database Schema
Already created - see prisma/schema.prisma

## Success Criteria
- [ ] All endpoints implemented with correct status codes
- [ ] 90%+ test coverage
- [ ] Response time <200ms for list endpoints
- [ ] Search uses PostgreSQL full-text search
- [ ] API documentation in Swagger format
```

**Worker's CLAUDE.md Evolution:**
```markdown
# Worker CLAUDE.md - Product Catalog

## Discovered Patterns

### Pagination Helper
Found reusable pagination in utils/pagination.ts:
```typescript
const paginate = (page: number, limit: number) => ({
  skip: (page - 1) * limit,
  take: limit
});
```

### Error Handling
Project uses custom AppError throughout:
```typescript
if (!product) {
  throw new AppError('Product not found', 404);
}
```

### Performance Optimization
Learned that Prisma includes are slow. Use select:
```typescript
// Slow
include: { category: true, images: true }

// Fast  
select: {
  id: true,
  name: true,
  price: true,
  category: { select: { name: true } }
}
```

### Search Implementation
PostgreSQL full-text search setup:
```sql
-- Already added to migration
ALTER TABLE products ADD COLUMN search_vector tsvector;
CREATE INDEX idx_products_search ON products USING GIN(search_vector);
```
```

#### Worker 2: Shopping Cart

Started after Worker 1 established patterns...

**Leveraged Knowledge:**
- Used same pagination helper
- Applied AppError pattern
- Knew about Prisma select optimization

### Results

- 3 workers completed 12 major features in 6 weeks
- Each worker's velocity increased 40% by third assignment  
- Code consistency high due to shared patterns
- 94% test coverage across project

## Example 2: SaaS Dashboard

### Project Context

Multi-tenant SaaS analytics dashboard:
- React with TypeScript
- GraphQL API
- MongoDB database
- Real-time updates with WebSockets

### Orchestration Strategy

```
Week 1-2: Foundation
├── Worker A: GraphQL schema and resolvers
└── Worker B: Authentication system

Week 3-4: Core Features  
├── Worker A: Real-time data pipeline
├── Worker B: Dashboard UI components
└── Worker C: Report generation

Week 5-6: Polish
├── Worker A: Performance optimization
├── Worker B: Mobile responsive design
└── Worker C: Export functionality
```

### Communication Example

**Worker Question:**
```markdown
## Need Architecture Decision

**Context:** Implementing real-time updates for dashboards

**Options Considered:**

1. **GraphQL Subscriptions**
   - Pros: Integrated with existing GraphQL
   - Cons: Complex scaling, stateful

2. **Server-Sent Events**  
   - Pros: Simple, HTTP/2 compatible
   - Cons: One-way only

3. **WebSockets with Socket.io**
   - Pros: Bi-directional, battle-tested
   - Cons: Additional dependency

**Recommendation:** Option 3 because we need bi-directional communication for collaborative features later.

Thoughts?
```

**Orchestrator Response:**
```markdown
Good analysis! Let's go with Socket.io for these additional reasons:

1. We're planning collaborative features in Q2
2. Socket.io has good MongoDB change stream integration  
3. Auto-reconnection will help with mobile users

Implementation notes:
- Use Redis adapter for scaling across multiple servers
- Implement room-based isolation for tenants
- See existing WebSocket auth in src/middleware/ws-auth.ts
```

### Knowledge Building

Worker C's CLAUDE.md after 3 assignments:

```markdown
# Worker CLAUDE.md - SaaS Dashboard Expert

## MongoDB Patterns

### Tenant Isolation
Every query must include tenantId:
```javascript
// Helper function discovered
const tenantScope = (tenantId) => ({
  ...baseQuery,
  tenantId: new ObjectId(tenantId)
});
```

### Aggregation Performance
- Always add tenantId as first stage
- Use $match before $group
- Index hints for large collections

## GraphQL Patterns

### DataLoader for N+1
Found existing dataloaders in src/loaders/
```javascript
// Pattern for new loaders
const userLoader = new DataLoader(async (ids) => {
  const users = await User.find({ _id: { $in: ids } });
  return ids.map(id => users.find(u => u.id === id));
});
```

### Error Handling
Custom GraphQL errors in src/errors/
- UserInputError for validation
- AuthenticationError for auth
- ForbiddenError for permissions

## Real-time Patterns

### Socket.io Rooms
- One room per tenant
- Sub-rooms for specific dashboards
- Leave all rooms on disconnect

### Event Naming
Convention: `entity:action`
- dashboard:update
- report:complete
- user:presence

## Testing Strategies

### GraphQL Testing
Use existing helper:
```javascript
const { query, mutate } = createTestClient(server);
```

### WebSocket Testing
Mock socket client in tests/mocks/socket.ts

### MongoDB Testing  
In-memory MongoDB for unit tests
Real MongoDB for integration tests
```

## Example 3: Migration Project

### Project Context

Migrating legacy PHP application to modern stack:
- Gradual migration strategy
- Maintain both systems during transition
- Zero downtime requirement

### Orchestration Approach

```markdown
## Migration Orchestration Plan

### Phase 1: Parallel Development
Worker A: New API development (Node.js)
Worker B: Database migration scripts
Worker C: Frontend components (React)

### Phase 2: Integration
Worker A: API gateway for routing
Worker B: Data sync services
Worker C: Feature parity testing

### Phase 3: Cutover
All workers: Bug fixes and optimization
```

### Special Considerations

**Orchestrator's CLAUDE.md Addition:**
```markdown
## Migration-Specific Guidance

### Dual System Maintenance
- Both systems share database (read-only for legacy)
- Use feature flags for gradual rollout
- Session sharing via Redis

### Worker Coordination
- Daily sync meetings at 10am
- Shared migration checklist in wiki
- Breaking changes require all-worker approval

### Rollback Strategy
Each PR must include:
- Rollback instructions
- Feature flag to disable
- Database migration down script
```

### Success Metrics

- Migrated 200k lines of code over 3 months
- Zero downtime during transition
- 3 workers maintained cohesion via PR communication
- Knowledge preserved for future migrations

## Example 4: Open Source Project

### Project Context

Contributing to popular open-source project:
- Multiple programming languages
- Strict contribution guidelines  
- Requires deep codebase knowledge

### Strategy

```markdown
## OSS Contribution Strategy

### Learning Phase (Week 1)
Worker A: Documentation improvements (easy first PRs)
Worker B: Bug fixes from "good first issue" labels
Worker C: Test coverage improvements

### Contributing Phase (Week 2-4)
Worker A: Feature implementation
Worker B: Performance optimizations  
Worker C: Security improvements

### Knowledge Sharing
Daily sync in private Discord
Shared CLAUDE.md in private repo
PR templates for consistency
```

### Results

- 15 PRs merged in first month
- Became recognized contributors
- Workers built expertise in different areas
- Knowledge base valuable for future contributions

## Lessons Learned

### What Works Well

1. **Clear Boundaries** - Workers don't step on each other
2. **Knowledge Accumulation** - Each assignment builds on last
3. **PR Communication** - Everything tracked and searchable
4. **Flexible Structure** - Adapt to project needs

### Challenges & Solutions

**Challenge:** Worker blocked on another worker's code
**Solution:** Create interface/contract first, implement after

**Challenge:** Merge conflicts on shared files
**Solution:** Assign file ownership clearly

**Challenge:** Inconsistent code style
**Solution:** Shared linting config, review checklist

**Challenge:** Knowledge silos forming
**Solution:** Weekly knowledge sharing, shared patterns doc

## Template: Starting Your Project

```bash
# 1. Create orchestrator from template
gh repo create my-orchestrator --template mboros1/orchestrator
cd my-orchestrator

# 2. Customize for your project
vim CLAUDE.md  # Add project context
vim ASSIGNMENT_TEMPLATE.md  # Add your requirements style
vim ONBOARDING_TEMPLATE.md  # Add your setup steps

# 3. Create first assignment
cd ~/my-project
git checkout -b feature/initial-setup
cp ~/my-orchestrator/ONBOARDING_TEMPLATE.md ./ONBOARDING.md
# ... customize and commit ...
gh pr create --title "Worker 1: Project Setup"

# 4. Monitor and iterate
gh pr list --assignee worker1
# Respond to questions
# Review and merge
# Repeat!
```

## Conclusion

Orchestrator works best when:
- You have clear feature boundaries
- You invest in initial setup
- You maintain responsive communication
- You encourage knowledge sharing
- You iterate on the process

Start small, learn what works for your team, and scale up gradually.

Return to [[Home]] or review [[Best Practices]]