# Real-World Examples

This section contains real projects that have implemented the Pragmatic Architecture framework. Each example documents the project's journey, what worked, and lessons learned.

## Why Examples Matter

Reading abstract principles is one thing. Seeing how a real project applied them is another. These examples help you:

- **See patterns in context**: How services, repos, and ports work together
- **Learn from experience**: Mistakes others made so you don't repeat them
- **Adapt for your situation**: Understand trade-offs and when to break the rules
- **Build confidence**: Know what's possible with this architecture

## Example Projects

### 1. [ex-ai-flows](./ex-ai-flows/)

**Status**: 🟢 Active | **Language**: Elixir | **Framework**: Phoenix

A real-time workflow builder for AI agents. This is the canonical example for the framework.

- **Focus**: Service orchestration, domain modeling, testing
- **Scale**: Medium (~10k LOC)
- **Complexity**: High (real-time features, OTP patterns)

Read this if you're:
- Building with Elixir/Phoenix
- Dealing with complex state management
- Need example of testing at scale

---

## How to Add Your Project

Found your project is a good fit? We'd love to document it here.

### Requirements

Your project should:
1. Use the 4-core patterns (Domain, Service, Repository, Port)
2. Have real, production code (not tutorials)
3. Be willing to share lessons learned (both wins and failures)
4. Have at least 2-3 hours for documentation

### Steps

1. **Create a directory**:
   ```bash
   mkdir 5-EXAMPLES/your-project-name
   ```

2. **Create core documents**:
   - `README.md` - Project overview
   - `AUDIT.md` - Initial assessment using AUDIT_TEMPLATE
   - `MIGRATION_PLAN.md` - What you planned to do
   - `PRINCIPLES_ADAPTED.md` - How you customized the framework
   - `LESSONS_LEARNED.md` - Key insights and failures
   - `CODE_EXAMPLES.md` - Annotated code snippets

3. **Use this template** for your README:

```markdown
# [Project Name]

## Overview

Brief description of what the project is.

### Quick Facts
- **Language/Framework**: [Elixir/Phoenix, Ruby/Rails, Python/FastAPI, Node/Express]
- **Team Size**: [1-10 people]
- **Codebase Size**: [~5k LOC, ~50k LOC, etc.]
- **Timeline**: [How long from start to production]

## What We Were Solving

The problem the project was trying to solve. Why did you need clean architecture?

## Architecture Decisions

How you applied the framework.

### Domain Layer

What domain objects matter. Why they're modeled this way.

### Service Layer

How services orchestrate. What dependencies they manage.

### Repository Layer

What data access patterns you use. How you abstract them.

### Ports & Adapters

What external systems you integrate with. How you test them.

## What Worked

✅ Things that went well. Why they worked.

## What Didn't Work

❌ Things you'd change. Why they failed.

## Key Metrics

- Test coverage: XX%
- Time to add feature: XY hours
- Bugs in production: X per month

## Code Examples

See CODE_EXAMPLES.md for annotated snippets.

## Lessons Learned

What you'd tell someone starting this journey.

## Next Time

What you'd do differently.
```

4. **Create LESSONS_LEARNED.md**:

```markdown
# Lessons Learned

## What We Got Right

### 1. [Specific decision]

Why this was good. What did it enable?

### 2. [Another decision]

...

## What We Got Wrong

### 1. [Specific mistake]

What we did. Why it failed. What we'd do instead.

### 2. [Another mistake]

...

## Technical Insights

### Testing

What testing strategy worked. What didn't.

### Dependency Injection

How we managed dependencies. Pain points.

### Error Handling

How we handled errors. Lessons about types/patterns.

## Team Insights

### Knowledge Transfer

How did new team members learn the patterns?

### Code Reviews

How did you maintain consistency?

### Velocity

Did clean architecture help or hurt? Why?

## Metrics

Compare before/after:
- Test coverage
- Bug rates
- Feature velocity
- Onboarding time
- Refactoring difficulty

## Recommendations

For teams starting with this framework...

For teams in your domain...

For your specific tech stack...
```

5. **Open a PR** with your example

### Questions?

If you're unsure about anything:
1. Check existing examples
2. Read the FAQ
3. Open an issue

---

## Guidelines

### What to Share

✅ Real code (sanitized for public)  
✅ Honest mistakes  
✅ Production metrics  
✅ Team feedback  
✅ Trade-offs and exceptions  

### What Not to Share

❌ Proprietary algorithms  
❌ Customer/user data  
❌ Security vulnerabilities  
❌ Excessive negative commentary  

### Code Examples

When including code:
- Use `// GOOD` and `// BAD` annotations
- Explain why something works or doesn't
- Show the progression (before → after)
- Link to principles it demonstrates

---

## Reading Order

### For Beginners

Read in this order:
1. ex-ai-flows/README.md (overview)
2. ex-ai-flows/CODE_EXAMPLES.md (patterns in action)
3. ex-ai-flows/PRINCIPLES_ADAPTED.md (customization)
4. ex-ai-flows/LESSONS_LEARNED.md (real experience)

### For Your Language

Read projects in your tech stack first.

### By Topic

Looking for something specific?

**Testing**: See testing section in any LESSONS_LEARNED.md  
**Error Handling**: See [project]/CODE_EXAMPLES.md sections  
**Dependency Injection**: See [project]/PRINCIPLES_ADAPTED.md  
**Domain Modeling**: See [project]/README.md  

---

## Contributing

Found a project worth documenting? Have improvements to existing examples?

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

---

**Last Updated**: Sat Dec 06 2025
