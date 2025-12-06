# Pragmatic Architecture Framework - Complete Index

## Your Framework is Ready

The `pragmatic-architecture/` folder contains a reusable framework for building maintainable, testable systems.

### ✅ What's Included (10 files ready to use)

| File | Purpose | Time to Read |
|------|---------|---|
| **README.md** | Start here - overview of the framework | 5 min |
| **QUICK_REFERENCE.md** | The 12 principles + patterns compressed | 10 min |
| **GETTING_STARTED.md** | Step-by-step guide for your first project | 20 min |
| **0-CORE/PRINCIPLES.md** | Detailed explanation of all 12 principles | 45 min |
| **0-CORE/PHILOSOPHY.md** | Why this approach matters (philosophy) | 30 min |
| **1-ASSESS/AUDIT_TEMPLATE.md** | Worksheet to evaluate your current architecture | Use as-is |
| **2-PLAN/MIGRATION_TEMPLATE.md** | Template to plan your refactoring | Use as-is |
| **FAQ.md** | Answers to common questions | Reference |
| **CONTRIBUTING.md** | How to add your examples and improvements | Reference |
| **STRUCTURE.md** | Map of the framework and what's planned | Reference |

---

## Quick Start (30 minutes)

### For the Impatient

```bash
cd pragmatic-architecture/
1. Open README.md (5 min)
2. Read QUICK_REFERENCE.md (10 min)
3. Skim STRUCTURE.md (5 min)
4. Follow GETTING_STARTED.md (10 min)
```

**You'll know**: What this is and how to use it

---

## Full Implementation (4-8 weeks)

### Week 1: Learn the Framework

- [ ] Read README.md
- [ ] Read QUICK_REFERENCE.md
- [ ] Read PHILOSOPHY.md (why this matters)
- [ ] Read PRINCIPLES.md (what each principle is)
- [ ] Share with team, discuss

**Outcome**: Team understands the approach

### Week 2: Audit Your Current State

- [ ] Copy AUDIT_TEMPLATE.md
- [ ] Fill out for your project (2-4 hours)
- [ ] Review with team
- [ ] Identify top 3 pain points

**Outcome**: You know what to fix first

### Week 3: Plan Your Migration

- [ ] Copy MIGRATION_TEMPLATE.md
- [ ] Create phases based on audit (4-8 hours)
- [ ] Get team/stakeholder approval
- [ ] Assign phase leads

**Outcome**: You have a roadmap

### Weeks 4+: Execute Phases

- [ ] Phase 1: Refactor first service/module (1-4 weeks)
- [ ] Phase 2: Refactor more modules (1-2 weeks each)
- [ ] Phase 3+: Continue until complete (ongoing)

**Outcome**: Better architecture

---

## Using This for Every Project

### Step 1: Copy to Your Project
```bash
cp -r pragmatic-architecture/ ~/my-project/docs/
```

### Step 2: Customize Templates
```bash
cp docs/1-ASSESS/AUDIT_TEMPLATE.md docs/my-project-audit.md
cp docs/2-PLAN/MIGRATION_TEMPLATE.md docs/my-project-plan.md
```

### Step 3: Fill Them In
Based on your specific project (2-4 hours total)

### Step 4: Execute
Follow your migration plan phase by phase

---

## The 12 Principles (Summary)

| # | Principle | Means | Benefits |
|---|-----------|-------|----------|
| 1 | Domain Logic Independent | Business logic ≠ frameworks | Testable without mocks |
| 2 | Side Effects Explicit | I/O is obvious, injected | No hidden dependencies |
| 3 | Errors Categorized | Validation ≠ Infrastructure | Handle each correctly |
| 4 | Data Structures Clear | Types, docs, examples | Prevent silent bugs |
| 5 | Services Orchestrate | Services ≠ Domain | Reuse, multiple interfaces |
| 6 | Infrastructure Isolated | DB behind interfaces | Swap implementations |
| 7 | Ports Enable Swapping | Depend on interfaces | Test with mocks |
| 8 | Testing Drives Design | Fast, cheap tests | Better architecture |
| 9 | Observability Built-In | Logging, tracing, monitoring | Debug production issues |
| 10 | Concurrency Explicit | Obvious what's concurrent | Prevent race conditions |
| 11 | Evolution Path Clear | Grows without redesign | Monolith → Microservices |
| 12 | Trade-Offs Explicit | Document decisions | Future devs understand |

See **PRINCIPLES.md** for full details.

---

## Reading Recommendations

### If You Have 30 Minutes
Read: README.md → QUICK_REFERENCE.md

### If You Have 2 Hours
Read: GETTING_STARTED.md → PHILOSOPHY.md → PRINCIPLES.md (skim)

### If You Have 4+ Hours
Do: Everything above + run the AUDIT_TEMPLATE.md + discuss with team

### If You Have Days/Weeks
Follow: GETTING_STARTED.md step-by-step for your first project

---

## File Organization

```
pragmatic-architecture/
├── Core Documentation
│   ├── README.md                  ← Start here
│   ├── QUICK_REFERENCE.md         ← Quick overview
│   ├── GETTING_STARTED.md         ← Step-by-step guide
│   ├── FAQ.md                     ← Common questions
│   ├── STRUCTURE.md               ← Framework map
│   └── CONTRIBUTING.md            ← How to improve
│
├── 0-CORE/                         ← Philosophy & Principles
│   ├── PHILOSOPHY.md              ← Why it matters
│   └── PRINCIPLES.md              ← What each principle is
│
├── 1-ASSESS/                       ← Evaluate your code
│   ├── AUDIT_TEMPLATE.md          ← Rate each principle
│   └── examples/                  ← (To be added)
│
├── 2-PLAN/                         ← Plan your migration
│   ├── MIGRATION_TEMPLATE.md      ← Plan your phases
│   └── examples/                  ← (To be added)
│
├── 3-IMPLEMENT/                    ← How-to guides
│   └── [patterns.md etc]          ← (To be added)
│
├── 4-LANGUAGE-SPECIFIC/            ← Language patterns
│   ├── elixir/                    ← (To be added)
│   ├── ruby/                      ← (To be added)
│   ├── python/                    ← (To be added)
│   └── javascript/                ← (To be added)
│
└── 5-EXAMPLES/                     ← Real projects
    └── [projects]                 ← (To be added)
```

---

## Next Steps

### Choose Your Path

**Path A: Learn First** (recommended for new projects)
1. README.md
2. PHILOSOPHY.md
3. PRINCIPLES.md
4. QUICK_REFERENCE.md
5. GETTING_STARTED.md

**Path B: Jump In** (recommended if you understand architecture)
1. QUICK_REFERENCE.md
2. GETTING_STARTED.md (Step 2)
3. Run AUDIT_TEMPLATE.md
4. Create MIGRATION_TEMPLATE.md
5. Execute

**Path C: Reference Only**
- Keep framework in your docs
- Go back to specific files as needed
- Use templates for each new project

---

## Success Criteria

After using this framework, you should have:

✅ Tests that run in seconds (not minutes)
✅ Clear separation between domain and infrastructure
✅ Easy to understand why code is organized a certain way
✅ New features take similar time to implement
✅ Bugs are less common and easier to find
✅ New team members are productive faster
✅ Code reviews are faster and more focused

---

## Getting Help

### For Questions About Principles
→ See `0-CORE/PRINCIPLES.md`

### For Language-Specific Help
→ Check `4-LANGUAGE-SPECIFIC/` (templates provided, examples TBD)

### For Project-Specific Situations
→ Read `FAQ.md`

### For Your Specific Use Case
→ Look for similar projects in `5-EXAMPLES/` (after your first project!)

---

## Adding Your Projects

Once you use this framework on a project, add your experience:

1. Create `5-EXAMPLES/your-project-name/`
2. Copy your audit, plan, and lessons learned
3. Share what worked and what didn't
4. Help others in similar situations

See `CONTRIBUTING.md` for details.

---

## The Pragmatic Philosophy

**Good architecture is the kind that:**
- Lets you move fast
- Doesn't require heroics to understand
- Breaks down into testable pieces
- Scales with your team
- Adapts to requirements without redesign

**Not the kind that:**
- Wins awards for cleverness
- Requires an advanced degree to understand
- Takes weeks to add a new feature
- Breaks when requirements change
- Makes your code 50% slower (performance > purity sometimes)

This framework is designed for the real world, where you have deadlines, changing requirements, and imperfect information.

---

## Philosophy Statement

The 12 principles represent hard-won knowledge from building real systems. They're not laws—they're guidelines that work in practice.

Apply them where they help most. Skip them where they don't. But understand the cost when you skip them.

Good luck. You've got this.

---

## Quick Links

- **Start here**: README.md
- **Quick overview**: QUICK_REFERENCE.md
- **Step-by-step**: GETTING_STARTED.md
- **Principles**: 0-CORE/PRINCIPLES.md
- **Why it matters**: 0-CORE/PHILOSOPHY.md
- **Evaluate your code**: 1-ASSESS/AUDIT_TEMPLATE.md
- **Plan your work**: 2-PLAN/MIGRATION_TEMPLATE.md
- **Common questions**: FAQ.md
- **How to improve this**: CONTRIBUTING.md
- **Framework map**: STRUCTURE.md

---

**Version**: 1.0
**Status**: Ready to Use
**Last Updated**: 2025

Built from the lessons learned in `ex_ai_flows` (Elixir/Phoenix). Designed to be reusable across languages and frameworks.
