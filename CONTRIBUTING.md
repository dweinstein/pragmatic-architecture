# Contributing to Pragmatic Architecture

Thanks for wanting to improve this framework. Your experience and lessons learned help everyone.

## Ways to Contribute

### 1. Real-World Examples

Have you used this framework on a project? Add it to `5-EXAMPLES/`.

**What we're looking for:**
- Your project name and language
- Your initial audit (how bad was it?)
- Your migration plan (what did you prioritize?)
- What worked and what didn't
- Key lessons learned
- Before/after metrics (test speed, bugs, etc.)

**How to add:**
1. Create `5-EXAMPLES/your-project-name/README.md`
2. Include:
   - AUDIT.md (your audit results)
   - MIGRATION_PLAN.md (what you did)
   - PRINCIPLES_ADAPTED.md (how you customized for your context)
   - LESSONS_LEARNED.md (what you discovered)
3. Link from `5-EXAMPLES/README.md`

**Example structure:**
```
5-EXAMPLES/
└── my-rails-app/
    ├── README.md (overview)
    ├── AUDIT.md (starting point)
    ├── MIGRATION_PLAN.md (what you did)
    ├── PRINCIPLES_ADAPTED.md (customizations)
    └── LESSONS_LEARNED.md (what worked/didn't)
```

### 2. Language-Specific Patterns

Know how to implement this in a language we don't cover?

**What we're looking for:**
- Language name (Ruby, Python, Rust, Go, etc.)
- Pattern examples (domain, service, repository, port)
- Code comments explaining the approach
- Language-specific idioms and conventions
- How this pattern maps to the 12 principles

**How to add:**
1. Create `4-LANGUAGE-SPECIFIC/{language}/patterns.md`
2. Include examples for:
   - Domain logic (pure functions/classes)
   - Service layer (orchestration)
   - Repository (data access)
   - Port/behavior (interface)
   - Testing approach
3. Add `4-LANGUAGE-SPECIFIC/{language}/examples/` with working code
4. Update `4-LANGUAGE-SPECIFIC/README.md` with link to new language

**Example structure:**
```
4-LANGUAGE-SPECIFIC/
└── rust/
    ├── patterns.md (how to implement in Rust)
    └── examples/
        ├── domain.rs
        ├── service.rs
        ├── repository.rs
        └── ports.rs
```

### 3. Improvements to Core Documents

Found a gap or confusion in the principles? Help us improve.

**What we accept:**
- Clarifications (rewording for clarity)
- Additional examples (showing edge cases)
- Missing scenarios (what about X?)
- Links to resources (books, papers, talks)
- Corrections (if something is wrong)

**What to do:**
1. Open an issue describing the improvement
2. If simple, submit a PR with the change
3. If complex, discuss in the issue first

### 4. Questions & Discussions

Stuck applying this to your project? 

**Share:**
- Your specific situation
- What you've tried
- What's confusing
- What worked or didn't work

This helps us improve the framework and helps others in your situation.

### 5. Feedback & Bug Reports

Found an error? Something doesn't make sense?

**Report:**
- What you expected
- What actually happened
- Your context (language, framework, team size)
- Steps to reproduce (if applicable)

## PR Guidelines

### Before You Start

1. Check if your idea aligns with the framework
   - Is it language-agnostic? (or clearly language-specific?)
   - Does it help teams apply the 12 principles?
   - Would you use it on your own projects?

2. Check existing issues/PRs
   - Someone might already be working on it
   - You can collaborate instead of duplicate work

### When You Submit a PR

**Good PR description includes:**
```markdown
## What

What are you adding/changing?

## Why

Why does this matter? What problem does it solve?

## Impact

- Does this change existing principles? (no)
- Does this add a new principle? (maybe, discuss)
- Would this help teams using the framework? (yes)

## Examples

If adding patterns or examples, include code.

## Questions

Any questions for the maintainer before approval?
```

### Code Style

For code examples:
- Clean, readable, idiomatic to the language
- Well-commented explaining the pattern
- Show both the pattern and how it fits the architecture

For documentation:
- Clear, conversational tone (like PHILOSOPHY.md)
- Concrete examples over abstract concepts
- Address "why" not just "how"

### Testing Examples

If your contribution includes code:
- Include tests that demonstrate the pattern works
- Show how to run the tests
- Include test output (showing tests pass)

## Review Process

1. **Initial Review** (maintainer)
   - Does it fit the scope?
   - Is the quality good?
   - Are there issues to address?

2. **Feedback** (if needed)
   - Maintainer suggests changes
   - You update the PR
   - Repeat until approved

3. **Merge**
   - PR is merged
   - Your contribution is live

Typical timeline: 3-7 days (depends on complexity and maintainer availability).

## Code of Conduct

Be respectful. We're all learning.

- Assume good intent
- Provide constructive feedback
- Welcome different perspectives
- Be patient with questions

## Common Contributions

### Adding a Language

**Effort**: 4-6 hours
**What you need**: Knowledge of the language, 3 example patterns, 1-2 paragraphs per pattern explaining how it works in that language.

**Files to create**:
- `4-LANGUAGE-SPECIFIC/{language}/patterns.md`
- `4-LANGUAGE-SPECIFIC/{language}/examples/domain.{ext}`
- `4-LANGUAGE-SPECIFIC/{language}/examples/service.{ext}`
- `4-LANGUAGE-SPECIFIC/{language}/examples/repository.{ext}`

**PR checklist**:
- [ ] Patterns follow language idioms
- [ ] Examples are runnable (or clearly show syntax)
- [ ] Explanations connect patterns to the 12 principles
- [ ] Examples are in `examples/` subdirectory
- [ ] `4-LANGUAGE-SPECIFIC/README.md` updated with link

### Adding a Project Example

**Effort**: 2-4 hours
**What you need**: Willingness to share your learnings, audit results, migration plan.

**Files to create**:
- `5-EXAMPLES/{project-name}/README.md` (overview)
- `5-EXAMPLES/{project-name}/AUDIT.md` (how you found the problems)
- `5-EXAMPLES/{project-name}/MIGRATION_PLAN.md` (what you did)
- `5-EXAMPLES/{project-name}/LESSONS_LEARNED.md` (what you discovered)

**Optional**:
- Code examples (before/after)
- Metrics (test speed improvement, etc.)
- Screenshots of audit/plan

**PR checklist**:
- [ ] Project name and language are clear
- [ ] Audit shows realistic starting point
- [ ] Plan is specific to your project
- [ ] Lessons learned are honest (what didn't work too)
- [ ] Metrics show actual improvement (if applicable)
- [ ] `5-EXAMPLES/README.md` updated with link

### Improving Core Docs

**Effort**: 1-2 hours
**What you need**: Clear explanation of the improvement.

**For clarifications**:
- Old text / New text
- Why the change helps
- Does it align with the principles?

**For examples**:
- Where in the doc
- What problem it solves
- Code or narrative example

**PR checklist**:
- [ ] Change improves clarity (not just personal preference)
- [ ] Examples are correct and idiomatic
- [ ] Grammar and spelling are correct
- [ ] Change aligns with existing tone

## Getting Help

Not sure how to contribute? Ask:

1. **Open an issue** asking how you can help
2. **Comment on existing issues** if you want to work on them
3. **Start with small changes** to get the feel for it

Everyone starts somewhere. Your perspective as a new contributor is valuable.

## Recognition

Contributors are recognized in:
- PR acknowledgment
- CONTRIBUTORS.md (if you add significant contributions)
- Project README (if you add a substantial example)

We appreciate your work, however big or small.

## Questions?

- Check `FAQ.md`
- Look at recent PRs for examples
- Open a discussion if you're unsure

Thanks for contributing. You're making this better for everyone.
