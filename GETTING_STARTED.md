# Getting Started with Pragmatic Architecture

Welcome! This guide walks you through using this framework for your first project.

## Step 1: Understand the Framework (1 hour)

### Read These (in order)

1. **README.md** (5 min) - Overview of the framework
2. **QUICK_REFERENCE.md** (10 min) - 12 principles compressed
3. **0-CORE/PHILOSOPHY.md** (20 min) - Why this approach matters
4. **0-CORE/PRINCIPLES.md** (25 min) - Each principle in detail

After this, you'll know:
- What the 12 principles are
- Why each matters
- How they relate to each other

## Step 2: Audit Your Project (2-4 hours)

### Copy the Template
```bash
cp 1-ASSESS/AUDIT_TEMPLATE.md MY_PROJECT_AUDIT.md
```

### Fill It Out

Go through each of the 12 principles:
1. **Rate** how well your project follows it (1-5)
2. **Note evidence** - What did you observe?
3. **Identify gaps** - What's missing?
4. **Score impact** - How much does this matter for your project?

### Review with Your Team

- [ ] Schedule 30-minute discussion
- [ ] Share your audit results
- [ ] Discuss which principles matter most
- [ ] Agree on priorities

**Outcome**: You know where your architecture is weak.

## Step 3: Create Your Migration Plan (4-8 hours)

### Copy the Template
```bash
cp 2-PLAN/MIGRATION_TEMPLATE.md MY_PROJECT_PLAN.md
```

### Fill It Out

1. **Describe current state** - How is the code organized now?
2. **Define desired state** - How do you want it organized?
3. **Plan phases** - What will you build in each phase?
4. **Estimate effort** - How long will each phase take?
5. **Identify risks** - What could go wrong?

### Use the Audit to Guide Phases

Your audit identified problems. These become phases:

**Example (from the audit):**
- Low score on "Domain Logic Independent" → Phase 1: Extract domain
- Low score on "Infrastructure Isolated" → Phase 2: Add repositories
- Low score on "Testing Drives Design" → Phase 3: Improve tests

### Review with Your Team

- [ ] Schedule 1-hour planning meeting
- [ ] Present the plan
- [ ] Get feedback and adjust
- [ ] Assign phase leads
- [ ] Get approval to start

**Outcome**: You have a realistic, team-approved plan.

## Step 4: Look at Examples (1-2 hours)

### Explore 5-EXAMPLES/

See how other projects used this framework:
- What did they audit?
- What phases did they choose?
- What worked? What didn't?
- What metrics improved?

### Look at Language-Specific Patterns

If your project is in Elixir, Ruby, Python, or JavaScript:
- Read `4-LANGUAGE-SPECIFIC/{your-language}/patterns.md`
- Review the examples
- Understand how patterns look in your language

**Outcome**: You see what success looks like.

## Step 5: Execute Phase 1 (1-4 weeks)

### Pick Your First Service/Module

Start small. Pick one:
- New feature you're building
- Painful area from the audit
- High-value logic

**Example**: User authentication service

### Implement the Architecture

Create the layers:

```
my_service/
├── domain/
│   └── user_domain.ex          # Pure logic
├── services/
│   └── create_user_service.ex  # Orchestration
├── adapters/
│   └── user_repository.ex      # Database access
├── ports/
│   └── user_repository.ex      # Interface
└── tests/
    ├── domain/
    ├── services/
    └── adapters/
```

### Write Tests

For each layer:
- [ ] Unit tests for domain (no mocks)
- [ ] Integration tests for service (with mocks)
- [ ] Acceptance tests for flow (optional)

### Get Code Review

- [ ] Share with team lead/reviewer
- [ ] Address feedback
- [ ] Get approval

### Celebrate!

You've completed Phase 1. Document what you learned:
- What was easy?
- What was hard?
- How long did it take vs. estimate?
- What would you do differently?

**Outcome**: First service is refactored. Pattern is established.

## Step 6: Execute Remaining Phases (Ongoing)

### Repeat the Process

For each phase:
1. Pick the scope (which modules/services)
2. Implement the architecture
3. Write tests
4. Get code review
5. Celebrate and document

### Go Faster Each Time

- Phase 1: Slow (learning)
- Phase 2: Faster (pattern is familiar)
- Phase 3+: Fast (muscle memory)

### Measure Progress

Track metrics from your migration plan:
- [ ] Test duration (should decrease)
- [ ] Code coverage (should increase)
- [ ] Feature development speed (should increase)
- [ ] Bug rate (should decrease)
- [ ] Onboarding time (should decrease)

## Quick Wins (Start Here)

If you want quick improvements before committing to full plan:

### Win #1: Extract Domain Logic (2-4 days)
Pick one service. Move pure logic to a domain module. Tests become instant.

### Win #2: Add a Service Layer (2-4 days)
Wrap that domain module in a service. Now you can test orchestration separately.

### Win #3: Add Repositories (3-5 days)
Move database access to a repository. Domain and service are now framework-agnostic.

After these three, you have a working example. Scaling up is just repetition.

## Common Mistakes to Avoid

❌ **Don't try to do everything at once**
- Pick one principle or module
- Do it completely
- Move to the next

❌ **Don't refactor without tests**
- Add tests while refactoring
- If you break something, tests catch it
- You can refactor faster because you have safety

❌ **Don't ignore team feedback**
- This is a team effort
- Different team members will see issues you don't
- Listen and adjust

❌ **Don't follow the framework blindly**
- Adapt it to your language and team
- If something doesn't work, change it
- The principles matter; the implementation details don't

✅ **Do start small**
- One module, one service, one principle
- Get comfortable with the pattern
- Then scale

✅ **Do measure progress**
- Before: How long do tests take? How many bugs?
- After: Compare
- Celebrate improvements

✅ **Do involve the team**
- Explain why you're doing this
- Show early wins
- Let them contribute
- Make it a team effort

✅ **Do document as you go**
- Why did you make this decision?
- What worked? What didn't?
- This helps the next person (and future you)

## Timeline Estimate

| Phase | Timeline | Effort |
|-------|----------|--------|
| Understanding | 1 hour | 1 person |
| Audit | 2-4 hours | 1-2 people |
| Planning | 4-8 hours | 2-3 people |
| Phase 1 (first service) | 1-2 weeks | 1-2 people |
| Phase 2 (next service) | 3-5 days | 1-2 people |
| Phase 3+ (remaining) | 3-5 days each | 1-2 people |
| **Total** | **4-8 weeks** | **Team effort** |

Varies by codebase size and team experience. First week is slowest.

## Getting Help

### Stuck on a principle?
→ Read `0-CORE/PRINCIPLES.md` section for that principle

### Stuck on your language?
→ Check `4-LANGUAGE-SPECIFIC/{your-language}/patterns.md`

### Stuck on your specific situation?
→ See if your question is in `FAQ.md`

### Still stuck?
→ Check the examples in `5-EXAMPLES/` for similar situations

### Really stuck?
→ Start smaller. Pick a simpler principle or module.

## Next Steps

1. **Today**: Read README.md + QUICK_REFERENCE.md (15 min)
2. **Tomorrow**: Read PHILOSOPHY.md + PRINCIPLES.md (45 min)
3. **This week**: Run the audit with your team (2-4 hours)
4. **Next week**: Create migration plan (4-8 hours)
5. **Week 3**: Start Phase 1 of your migration (ongoing)

You've got this. Start small, build momentum, celebrate wins.

Good luck!
