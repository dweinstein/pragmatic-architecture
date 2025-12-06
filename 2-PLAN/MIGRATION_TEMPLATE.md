# Architecture Migration Plan

Use this template to plan your architecture improvements.

**Project Name**: _________________________________
**Date Created**: _________________________________
**Planning Team**: _________________________________

---

## Executive Summary

**Current State**:
[Use findings from AUDIT_TEMPLATE.md. Summarize the biggest gaps.]

**Desired State**:
[What will good architecture look like for this project?]

**Why Now**:
[What triggered this migration? Problems, pain points, opportunities?]

---

## Current Architecture

### Overview

Describe your current architecture in 1-2 paragraphs:

_________________________________________________________________

_________________________________________________________________

### Key Characteristics

- **Monolith / Microservices / Hybrid**: _______________
- **Primary Language/Framework**: _______________
- **Database(s)**: _______________
- **Main Pain Points**: 
  1. _______________
  2. _______________
  3. _______________

### Team Structure

- **Size**: ____ people
- **Experience Level**: ☐ Beginners  ☐ Intermediate  ☐ Advanced  ☐ Mixed
- **Availability**: ____ hours/week total
- **Constraints**: _______________

---

## Desired Architecture

### Vision Statement

In 1 sentence: What will be different after this migration?

_________________________________________________________________

### Principles We're Adopting

Check which principles you're targeting (from the audit):

- ☐ 1. Domain Logic Independent
- ☐ 2. Side Effects Explicit
- ☐ 3. Errors Categorized
- ☐ 4. Data Structures Clear
- ☐ 5. Services Orchestrate, Domain Executes
- ☐ 6. Infrastructure Isolated
- ☐ 7. Ports Enable Swappable
- ☐ 8. Testing Drives Design
- ☐ 9. Observability Built-In
- ☐ 10. Concurrency Explicit
- ☐ 11. Evolution Path Clear
- ☐ 12. Trade-Offs Explicit

### Target Architecture Diagram

```
Draw or describe your target architecture:

┌─────────────────────────────────┐
│   HTTP, CLI, Jobs, Webhooks     │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Services (Orchestration)      │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Domain (Pure Logic)           │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Infrastructure (Adapters)     │
└─────────────────────────────────┘
```

Or describe it:
_________________________________________________________________

---

## Migration Phases

### Phase 1: Foundation

**Goals**: 
- ☐ _______________
- ☐ _______________
- ☐ _______________

**Scope**:
What modules/features will you refactor first?

_________________________________________________________________

**Tasks**:
1. _______________
2. _______________
3. _______________
4. _______________

**Dependencies**:
What needs to be done before this phase?

_________________________________________________________________

**Effort Estimate**: ☐ 1-2 weeks  ☐ 2-4 weeks  ☐ 1 month  ☐ 1-2 months

**Team Assignment**:
- Lead: _______________
- Reviewers: _______________

**Success Criteria**:
- [ ] _______________
- [ ] _______________
- [ ] _______________

**Risks**:
1. Risk: _______________ → Mitigation: _______________
2. Risk: _______________ → Mitigation: _______________

---

### Phase 2: [Phase name]

**Goals**: 
- ☐ _______________
- ☐ _______________

**Scope**:
_________________________________________________________________

**Tasks**:
1. _______________
2. _______________
3. _______________

**Dependencies**:
- Must complete: Phase 1
- Other: _______________

**Effort Estimate**: ☐ 1-2 weeks  ☐ 2-4 weeks  ☐ 1 month  ☐ 1-2 months

**Team Assignment**:
- Lead: _______________

**Success Criteria**:
- [ ] _______________
- [ ] _______________

**Risks**:
1. Risk: _______________ → Mitigation: _______________

---

### Phase 3+: [Add more phases as needed]

[Repeat the structure above for each phase]

---

## Timeline

### Gantt View

```
Phase 1 ████████ (weeks 1-2)
Phase 2     ██████████ (weeks 3-5)
Phase 3          ████████ (weeks 6-8)
```

### Calendar

| Week | Phase | Milestones |
|------|-------|-----------|
| 1-2 | Phase 1 | [milestone] |
| 3-5 | Phase 2 | [milestone] |
| 6-8 | Phase 3 | [milestone] |

### Total Effort

**Estimated duration**: _______ weeks
**Team capacity**: _______ hours/week
**Total person-hours**: _______ hours

---

## Resources Needed

### Tools/Services
- [ ] _______________
- [ ] _______________

### Documentation to Create
- [ ] _______________
- [ ] _______________

### Training Needed
- [ ] Team meeting on PRINCIPLES.md
- [ ] Code review workshops
- [ ] _______________

### Budget
- If applicable: $_______________

---

## Risk Management

### Critical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| [Risk] | High/Med/Low | High/Med/Low | [Plan] |
| [Risk] | High/Med/Low | High/Med/Low | [Plan] |
| [Risk] | High/Med/Low | High/Med/Low | [Plan] |

### How We'll Monitor Risks

- Weekly check-ins
- Code review sign-off
- _______________

### Fallback Plans

**If we fall behind schedule**:
_________________________________________________________________

**If a phase reveals major issues**:
_________________________________________________________________

**If team bandwidth changes**:
_________________________________________________________________

---

## Quality Assurance

### Code Review Process

- Every PR requires review from: _______________
- Focus areas: Tests, architecture compliance, documentation
- Review checklist: [Link to checklist or describe]

### Testing Strategy

**Unit Tests** (target: ______%)
- What to test: Domain logic
- Tools: _______________
- How to run: _______________

**Integration Tests** (target: ______%)
- What to test: Services with mocked adapters
- Tools: _______________
- How to run: _______________

**End-to-End Tests** (target: ______%)
- What to test: Critical user flows
- Tools: _______________
- How to run: _______________

### Before/After Metrics

We'll measure progress with:

| Metric | Before | Target | How to Measure |
|--------|--------|--------|----------------|
| Test suite duration | ___s | ___s | `mix test` |
| Test coverage | __% | __% | Coverage tool |
| Lines in average function | ___ | ___ | Code analysis |
| Functions with documentation | __% | __% | Manual count |
| Can test logic without DB | No/Yes | Yes | Try it |

---

## Communication Plan

### Team Updates
- **Frequency**: Weekly / Bi-weekly / Monthly
- **Format**: Standup / Email / Slack / Meeting
- **Attendees**: _______________

### Stakeholder Updates
- **Frequency**: Weekly / Bi-weekly / Monthly
- **What we'll share**: Progress, blockers, risks
- **Attendees**: _______________

### Documentation
- Where to find architecture docs: _______________
- How to stay current: _______________
- Who maintains docs: _______________

---

## Rollback Plan

**If something goes seriously wrong**, how do we revert?

**Backup strategy**: 
- [ ] Version control (always available)
- [ ] Database snapshots (if changed)
- [ ] Other: _______________

**Decision point for rollback**:
- Who decides: _______________
- Criteria: [e.g., "If Phase 1 takes >3 weeks"]

**Estimated rollback time**: _____ hours

---

## Post-Migration

### Stabilization (Week after completion)

- [ ] Monitor for bugs
- [ ] Gather team feedback
- [ ] Fix any regressions
- [ ] Update documentation

**Owner**: _______________

### Lessons Learned

**After each phase**, capture:
- What went well
- What was harder than expected
- What surprised us
- How to improve next time

### Handoff

**Who will maintain the new architecture?**
- Day-to-day: _______________
- Questions/emergencies: _______________
- Documentation updates: _______________

---

## Success Criteria (Overall)

✅ This migration is successful if:

- [ ] All phases complete within estimated effort
- [ ] Test suite runs in <30 seconds
- [ ] Code review time decreases by 20%+
- [ ] New features take less time to build
- [ ] Team feels more confident in the code
- [ ] _______________
- [ ] _______________

❌ This migration is unsuccessful if:

- [ ] Phases take >2x estimated effort
- [ ] Major bugs appear in production
- [ ] Team abandons the new patterns
- [ ] _______________

---

## Approvals

**Planning Team**: Sign off that this plan is realistic

| Name | Role | Date | Signature |
|------|------|------|-----------|
| ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ |

---

## Appendix: Detailed Task Breakdown

### Phase 1: Detailed Tasks

**Task 1.1: [Task name]**
- Effort: __ hours
- Owner: _______________
- Acceptance: [ ] _______________

**Task 1.2: [Task name]**
- Effort: __ hours
- Owner: _______________
- Acceptance: [ ] _______________

[Repeat for each task]

---

## Appendix: Reference Examples

### Similar Projects That Did This

Have you found other projects that migrated to this architecture?

**Project**: _______________
**Language**: _______________
**Effort**: _______________
**Lessons**: _______________

---

## Appendix: Decision Log

Major decisions made during planning:

| Decision | Alternative | Why Chosen | Date |
|----------|-------------|-----------|------|
| [Decision] | [Alt 1, Alt 2] | [Reasoning] | [Date] |

---

## Notes

Use this space for additional context:

_________________________________________________________________

_________________________________________________________________

_________________________________________________________________

---

## Next Steps

1. ☐ Share plan with team for feedback
2. ☐ Get stakeholder approval
3. ☐ Create detailed task breakdown
4. ☐ Assign phase leads
5. ☐ Schedule kickoff meeting
6. ☐ Begin Phase 1
