# Frequently Asked Questions

## Architecture & Design

### Q: Do I really need all 12 principles?

**A:** No. Start with three:

1. **Domain Logic Independent** (#1) - Get the biggest wins (testability)
2. **Services Orchestrate** (#5) - Enable reuse
3. **Testing Drives Design** (#8) - Make it obvious when to stop

These three give you 80% of the value. Add others as pain points emerge.

### Q: My codebase is a mess. Where do I start?

**A:** Run the audit: `cp 1-ASSESS/AUDIT_TEMPLATE.md MY_AUDIT.md`

Score each principle 1-5. Your lowest scores are your biggest pain points.

Then prioritize by: **Impact × Effort** (high impact + low effort first).

### Q: Can I do this incrementally?

**A:** Yes. Do it module by module, feature by feature.

Pick one service (e.g., user authentication). Refactor it completely. Let others be "bad" for now.

After the first one, the pattern becomes obvious. Then it's faster.

### Q: How much extra code will I write?

**A:** 20-30% more, mostly structure.

**Before:**
```
app/
  models/
  controllers/
  views/
```

**After:**
```
app/
  domain/          ← New
  services/        ← New
  adapters/        ← New
  ports/           ← New
  models/
  controllers/
  views/
```

But the code is simpler in each file, so it's easier to understand and test.

### Q: Will this make my code slower?

**A:** ~5% slower. Negligible in practice.

Extra function calls are cheap. If performance matters, you'll profile anyway.

Better to have slow, correct code than fast, broken code.

### Q: What if I'm the only one using this code?

**A:** Still valuable. You'll understand it better in 3 months.

You'll waste less time debugging weird interactions. Your future self will thank you.

### Q: How do I know if I'm doing it right?

**A:** Your tests should:
- Run in seconds (not minutes)
- Not require a database
- Mock external services
- Test business logic, not implementation

Your code should:
- Have one reason to change per class/module
- Have clear data shapes
- Have obvious error paths
- Have logging at key points

---

## Languages & Frameworks

### Q: Can I do this in Rails?

**A:** Yes. 

- Domain = Plain Ruby Objects (POROs)
- Service = Service Object classes
- Repository = Custom model methods or separate class
- Port = Modules with define_method

Example: `4-LANGUAGE-SPECIFIC/ruby/patterns.md`

### Q: Can I do this in Django?

**A:** Yes.

- Domain = Python classes/functions
- Service = Service classes or functions
- Repository = Manager classes or separate class
- Port = Abstract base classes (ABC)

### Q: Can I do this in Node.js/Express?

**A:** Yes.

- Domain = Pure functions or classes
- Service = Middleware/route handlers
- Repository = DAL (Data Access Layer) classes
- Port = Interfaces or abstract classes (with TypeScript)

### Q: What about legacy frameworks?

**A:** You can do this in any language/framework.

The principles are language-agnostic. Adapt the patterns to your idiom.

### Q: I'm using a frameworkless architecture (microkernel, etc.). Does this apply?

**A:** Yes, even more so.

The layering becomes more important because you don't have a framework to guide you.

---

## Team & Organization

### Q: Our team is just one person. Is this worth it?

**A:** For hobby projects: probably not.

For systems you'll maintain for years: absolutely.

You'll spend less time debugging and more time building.

### Q: My team doesn't care about code quality. Should I still do this?

**A:** Start with the pain points:

- "Tests are slow" → Separate domain logic
- "New features break things" → Add repositories
- "Onboarding takes forever" → Add documentation and clean structure

Once they see benefits, they'll care.

### Q: How do I convince my team to do this?

**A:** Show them a metric:

- Run audit, measure test speed (probably slow)
- Refactor one service completely
- Compare test speed (probably much faster)
- That's your proof

Or do it on one small module as an experiment.

### Q: What if someone on my team refuses to follow the pattern?

**A:** Have a conversation:

1. Show them why it matters (shared pain point)
2. Show them the pattern works (working example)
3. Set expectations in code review
4. Celebrate good examples

If they still resist, maybe it's not the right pattern for them (or your team).

### Q: Do I need to teach my team all 12 principles?

**A:** No. Teach them three:

1. Where does business logic live? (Domain)
2. Where does orchestration happen? (Service)
3. Where does I/O happen? (Adapter/Repository)

That's enough to read and review code correctly.

---

## Implementation

### Q: Should I refactor old code or just apply this to new code?

**A:** Both.

**For new code:**
- Apply principles from the start
- Don't compromise

**For old code:**
- Start with high-pain modules
- Refactor one at a time
- Don't refactor everything at once

### Q: What's a realistic timeline?

**A:**
- **Understanding** (reading docs): 2-4 hours
- **Small module**: 1-2 days
- **Medium service**: 1 week
- **Large codebase**: 4-12 weeks

The first one is slowest. After that, it's muscle memory.

### Q: How do I know when a phase is done?

**A:** Check your success criteria from the migration plan:

- [ ] Tests pass
- [ ] Code review approved
- [ ] Documentation updated
- [ ] Performance metrics met
- [ ] Team agrees on approach

If all ✅, phase is done.

### Q: What if Phase 1 reveals major problems?

**A:** That's good. You found issues early.

Adjust the plan. Maybe Phase 2 becomes Phase 1b. That's fine.

Document what you learned and move forward.

### Q: Can I test as I refactor, or should I refactor then test?

**A:** Test as you refactor.

Red → Green → Refactor (TDD).

This keeps you from breaking things.

---

## Troubleshooting

### Q: My domain logic still has I/O. How do I separate it?

**A:** Inject the I/O as a dependency:

```elixir
# ❌ Before
def process_order(order_id) do
  order = Repo.get(order_id)  # I/O in domain
  ...
end

# ✅ After
def process_order(order, fetch_user) do
  # order passed in (no I/O)
  user = fetch_user.(order.user_id)  # I/O injected
  ...
end
```

Callers decide how to fetch the user.

### Q: My tests are still slow. What's wrong?

**A:** Check:

1. Are you still hitting the database? (Use mocks)
2. Are you making network calls? (Mock them)
3. Are you sleeping in tests? (Don't)
4. Are you doing expensive operations? (Defer or mock)

Profile a slow test: `require 'benchmark'` and measure each line.

### Q: I have circular dependencies. How do I fix it?

**A:** Circular dependencies mean the layers are mixed.

Ask: "Which layer does this logic belong in?"

Often you have domain logic in the service, or infrastructure in the domain.

Move it to the right layer.

### Q: How do I handle authentication/authorization?

**A:** Authentication happens in the service layer:

```elixir
# Service
def get_user(user_id, user_repo, current_user) do
  if current_user.id == user_id or current_user.admin? do
    user_repo.get(user_id)
  else
    {:error, :unauthorized}
  end
end
```

Domain doesn't care about permissions. Service enforces them.

### Q: How do I handle transactions?

**A:** Transactions happen at the repository/infrastructure level:

```elixir
def create_user_and_send_email(email, user_repo, mail_service) do
  Repo.transaction(fn ->
    {:ok, user} = user_repo.create(email)
    {:ok, _} = mail_service.send_verification(user.email)
    user
  end)
end
```

Service orchestrates. Infrastructure handles transactionality.

### Q: My service layer is getting big. Is that a problem?

**A:** Maybe. Depends on complexity:

- **Small**: <500 lines of orchestration logic → fine
- **Medium**: 500-2000 lines → consider breaking into multiple services
- **Large**: >2000 lines → definitely split

If a service is too big, you have multiple concerns. Split them.

---

## Testing

### Q: How much testing should I do?

**A:** Aim for:

- **60-70%** domain logic tests (unit, no mocks)
- **20-30%** service tests (integration, with mocks)
- **5-10%** end-to-end tests (critical user flows)

Don't aim for 100% coverage. Aim for the right coverage.

### Q: How do I mock in my language?

**A:**
- **Elixir**: Built-in mocking with Mox, or test-specific modules
- **Ruby**: RSpec with `double`, `instance_double`
- **Python**: `unittest.mock.Mock` or Pytest fixtures
- **JavaScript**: Jest mocks, Sinon, or test doubles

See `4-LANGUAGE-SPECIFIC/{lang}/patterns.md` for examples.

### Q: Should I test the adapters/repositories?

**A:** Yes, but separately.

- **Unit**: Test the adapter in isolation (mock the database driver)
- **Integration**: Test the adapter with a real database (separate test database)
- **E2E**: Test the full flow (real database + real external services)

Each serves a different purpose.

---

## Deployment & Operations

### Q: How do I deploy this gradually?

**A:** Use feature flags:

```elixir
case Config.use_new_architecture?() do
  true -> Services.NewCreateUser.execute(...)
  false -> Controllers.CreateUser.handle(...)
end
```

Deploy new code with feature flag off. Enable for 10% of users. Expand gradually.

### Q: What observability do I need?

**A:** Minimum:
- Error logging with context
- Request/response logging
- Performance metrics (duration, items processed)

Nice to have:
- Distributed tracing
- Application monitoring (APM)
- Custom business metrics

### Q: How do I monitor if the architecture is working?

**A:** Track:
- Test duration (should ↓)
- Test pass rate (should ↑)
- Time to implement feature (should ↓)
- Bugs per release (should ↓)
- New developer onboarding time (should ↓)

Measure before and after the migration.

---

## Troubleshooting Architecture Decisions

### Q: Should this logic be in domain or service?

**A:** Ask: "Does this need to be tested without external systems?"

- Yes → Domain
- No → Service

### Q: Should I create a repository for this?

**A:** Ask: "Might I need a different implementation later?"

- Yes (e.g., PostgreSQL now, maybe MySQL later) → Repository
- No (tightly coupled to framework) → Direct

### Q: Should I create a port/behavior for this?

**A:** Ask: "Will I test this with a mock?"

- Yes → Create a port/behavior
- No → Maybe not needed (yet)

### Q: Is my service layer getting too fat?

**A:** Signs of too much responsibility:
- >500 lines of code
- >5 different concerns
- Hard to name (use "and" in the name)

Solution: Split into multiple services.

---

## When to Break the Rules

### Q: When should I violate these principles?

**A:** When the cost > benefit:

- **Prototype/spike**: All bets are off
- **Throwaway code**: Don't over-engineer
- **Trivial systems**: <5 functions → overhead > benefit
- **Performance-critical path**: If profiling shows framework overhead is the problem (unlikely)

But know what you're giving up (testability, reusability, clarity).

### Q: What if my team just won't do this?

**A:** Try:

1. Show benefits with one module
2. Make it an experiment ("Let's try this for 2 weeks")
3. Celebrate early wins
4. Adjust the approach if needed

If they still won't adopt it, respect their autonomy. You can still apply it to your own code.

---

## Learning & Getting Better

### Q: Where can I see examples?

**A:** 
- `5-EXAMPLES/` - Real projects using this framework
- `4-LANGUAGE-SPECIFIC/` - Language-specific patterns
- Open source projects (look for clean separation of concerns)

### Q: What should I read next?

**A:** In order:
1. `0-CORE/PHILOSOPHY.md` - Why this matters
2. `0-CORE/PRINCIPLES.md` - Each principle in detail
3. `4-LANGUAGE-SPECIFIC/{your-lang}/patterns.md` - How to apply in your language
4. Real code examples - See it in action

### Q: How do I get better at architecture?

**A:**
- Apply to 3-4 projects → Patterns become obvious
- Review others' code → See different approaches
- Discuss trade-offs with team → Refine your thinking
- Read about DDD, hexagonal architecture, clean architecture → Deepen understanding

### Q: What if this doesn't work for my project?

**A:** That's possible. Maybe:

- Your domain is genuinely simple (no need for layers)
- Your constraints are different (pure performance, hard latency requirements)
- Your team is very small (high overhead relative to benefit)
- You have a different paradigm (functional programming, actor model, etc.)

Adapt the principles to your reality. Don't force-fit the framework.

---

## Meta Questions

### Q: Who created this framework?

**A:** Born from hard experience on `ex_ai_flows` (Elixir/Phoenix system).

Generalized to apply across languages because the problems are universal.

### Q: Can I contribute examples?

**A:** Yes! See `CONTRIBUTING.md`

### Q: Is this open source?

**A:** Yes. MIT license.

### Q: What if I find a bug or issue with the framework?

**A:** File an issue or PR. This is a living document.

### Q: How do I cite this?

**A:** 
```
Pragmatic Architecture Framework
https://github.com/[yourname]/pragmatic-architecture
Licensed under MIT
```

---

## Still Have Questions?

Check:
1. `QUICK_REFERENCE.md` - 5-minute overview
2. `0-CORE/PRINCIPLES.md` - Detailed principles
3. `4-LANGUAGE-SPECIFIC/` - Language-specific help
4. `5-EXAMPLES/` - Real implementations
5. Create an issue or discussion if you get stuck

Good luck. You've got this.
