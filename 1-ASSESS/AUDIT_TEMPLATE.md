# Architecture Audit Template

Use this worksheet to assess how well your project aligns with the 12 principles.

**Project Name**: _________________________________
**Date of Audit**: _________________________________
**Auditor(s)**: _________________________________

---

## Project Context

Answer these to set the stage:

**Language/Framework**: _________________________________

**Team Size**: ☐ Solo  ☐ 2-3 people  ☐ 4-7 people  ☐ 8+ people

**Codebase Age**: ☐ <3 months  ☐ 3-12 months  ☐ 1-2 years  ☐ 2+ years

**Expected Lifetime**: ☐ Throwaway  ☐ <6 months  ☐ 6-12 months  ☐ 1+ years

**Lines of Code** (rough): ☐ <1K  ☐ 1-5K  ☐ 5-10K  ☐ 10K+

**Key Priorities** (pick top 3):
- ☐ Speed of development
- ☐ Code quality/maintainability
- ☐ Testability
- ☐ Performance
- ☐ Scalability
- ☐ Team onboarding
- ☐ Extensibility (adding new features)

---

## Principles Assessment

For each principle:
1. **Rate** current state (1-5 scale: 1=doesn't exist, 5=excellent)
2. **Evidence** - What did you observe?
3. **Gap** - What's missing?
4. **Impact** - How much does this matter for your project?
5. **Effort** - What would it take to improve?

---

### 1. Domain Logic is Independent

**Definition**: Business logic depends on nothing except data and other domain logic.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence** (observations):
- Does domain logic directly import database libraries? Yes / No / Partially
- Does domain logic make network calls? Yes / No / Partially
- Does domain logic read files or configuration? Yes / No / Partially
- Example of violation: ___________________________

**Gap** (what's missing):
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 2. Side Effects are Explicit

**Definition**: Code that interacts with the outside world (I/O, network, time) is isolated and explicit.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Is time dependency injected or called directly? Injected / Direct / Mixed
- Are API calls buried in domain logic? Yes / No / Partially
- Can you test business logic without mocking time? Yes / No
- Example of violation: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 3. Errors are Categorized

**Definition**: Different types of errors are distinguished (validation, domain, infrastructure).

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- How many error types exist? ______
- Are validation errors different from infrastructure errors? Yes / No / Partially
- Can you tell the difference by looking at code? Yes / No
- Example error structure: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 4. Data Structures are Clear

**Definition**: Input/output data shapes are documented (types, schemas, examples).

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Do functions have type specs/annotations? Yes / No / Partially
- Do functions have documentation? Yes / No / Partially
- Are input requirements clear? Yes / No / Partially
- Can a new person use a function without asking? Yes / No

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 5. Services Orchestrate, Domain Executes

**Definition**: Services handle request translation. Domain handles pure business logic.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Is there a service layer? Yes / No / Partial
- Where does business logic live? HTTP handlers / Separate domain / Mixed
- Can you use domain logic from multiple entry points? Yes / No / Hard
- Example of mixed concerns: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 6. Infrastructure is Isolated

**Definition**: Database, APIs, files, caching are abstracted behind interfaces.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Do domain/services depend on database libraries directly? Yes / No / Partially
- Is there a repository/adapter layer? Yes / No / Partial
- Can you swap databases without touching domain? Yes / No / Unsure
- Example of direct coupling: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 7. Ports Enable Swappable Implementations

**Definition**: Interfaces (behaviors, traits) define dependencies, not concrete implementations.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Are there behavior/trait/interface definitions? Yes / No / Few
- Do services depend on interfaces or concrete classes? Interfaces / Concrete / Mixed
- Can you test by injecting a mock? Yes / No / Hard
- Example where concrete dependency is required: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 8. Testing Drives Design

**Definition**: Architecture is judged by how easily it can be tested without external services.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- What % of code can be unit tested without a database? ______%
- How long do tests take to run? ______s
- Do tests require setup/fixtures? Yes / No / Sometimes
- What's preventing more unit tests? ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 9. Observability is Built-In

**Definition**: Logging, monitoring, tracing are part of design.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- What percentage of functions have logging? ______%
- Can you trace a request through the system? Yes / No / Partially
- Can you find errors in production logs? Easily / Sometimes / Hard
- Example of missing observability: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 10. Concurrency is Explicit

**Definition**: Concurrent operations are managed intentionally.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Can you tell which code runs concurrently? Yes / No / Unclear
- Are there race conditions? Yes / No / Unknown
- Is concurrency strategy documented? Yes / No / Partially
- Example of unclear concurrency: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 11. Evolution Path is Clear

**Definition**: Architecture allows growth (monolith → microservices, add caching, etc.).

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Is architecture documented? Yes / No / Partially
- Where would you add caching? ___________________________
- Where would you add a queue? ___________________________
- How would you split into microservices? ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

### 12. Trade-Offs Are Explicit

**Definition**: Documentation explains why we chose this approach and what we sacrificed.

**Rating**: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5

**Evidence**:
- Is there an ARCHITECTURE.md? Yes / No
- Are design decisions documented? Yes / No / Partially
- Can you understand why code is structured this way? Yes / No / Sometimes
- Example of undocumented decision: ___________________________

**Gap**:
___________________________________________________

**Impact for your project**: ☐ Critical  ☐ High  ☐ Medium  ☐ Low  ☐ Not needed

**Effort to improve**: ☐ 1 day  ☐ 1 week  ☐ 2+ weeks  ☐ 1+ month

**Notes**:
___________________________________________________

---

## Summary

### Scores

| Principle | Score | Impact | Effort |
|-----------|-------|--------|--------|
| 1. Independent | /5 | C/H/M/L | D/W/2W/1M |
| 2. Explicit Effects | /5 | C/H/M/L | D/W/2W/1M |
| 3. Categorized Errors | /5 | C/H/M/L | D/W/2W/1M |
| 4. Clear Data | /5 | C/H/M/L | D/W/2W/1M |
| 5. Services Orchestrate | /5 | C/H/M/L | D/W/2W/1M |
| 6. Infrastructure Isolated | /5 | C/H/M/L | D/W/2W/1M |
| 7. Ports Enable Swapping | /5 | C/H/M/L | D/W/2W/1M |
| 8. Testing Drives Design | /5 | C/H/M/L | D/W/2W/1M |
| 9. Observability Built-In | /5 | C/H/M/L | D/W/2W/1M |
| 10. Concurrency Explicit | /5 | C/H/M/L | D/W/2W/1M |
| 11. Evolution Path Clear | /5 | C/H/M/L | D/W/2W/1M |
| 12. Trade-Offs Explicit | /5 | C/H/M/L | D/W/2W/1M |
| **Total** | **/60** | | |

### Overall Assessment

**Current State**: 
- 1-15 points: Fundamental refactoring needed
- 16-30 points: Major improvements possible
- 31-45 points: Good alignment, focused improvements
- 46-60 points: Excellent, maintain standards

**Your score: ___ / 60**

**Interpretation**: ___________________________________________________

---

## Prioritization

### High Priority (Critical + High Impact)
These give the biggest bang for the buck:

1. ___________________________________________________
2. ___________________________________________________
3. ___________________________________________________

**Estimated effort**: _______ weeks

---

### Medium Priority (High Impact, lower effort)
These improve a lot with minimal work:

1. ___________________________________________________
2. ___________________________________________________

**Estimated effort**: _______ weeks

---

### Low Priority (Can wait)
These are important but lower impact:

1. ___________________________________________________
2. ___________________________________________________

**Estimated effort**: _______ weeks

---

## Action Plan

### Phase 1: Foundation (Pick highest-value + lowest-effort items)

**Goal**: Get the biggest improvement with minimal effort

**Principles to address**:
- ☐ Principle __: Action ________________________
- ☐ Principle __: Action ________________________
- ☐ Principle __: Action ________________________

**Timeline**: ______ weeks
**Team**: _________________
**Success criteria**:
- [ ] _________________________________
- [ ] _________________________________
- [ ] _________________________________

---

### Phase 2: Build on Foundation

**Principles to address**:
- ☐ Principle __: Action ________________________
- ☐ Principle __: Action ________________________

**Timeline**: ______ weeks
**Success criteria**:
- [ ] _________________________________
- [ ] _________________________________

---

### Phase 3: Polish and Maintain

**Principles to address**:
- ☐ Principle __: Action ________________________
- ☐ Principle __: Action ________________________

**Timeline**: ______ weeks
**Success criteria**:
- [ ] _________________________________
- [ ] _________________________________

---

## Customizations Needed

Some principles may need adaptation for your context.

### Which principles need adaptation?

**Principle**: _____________________________

**Why**: _________________________________________________

**How we'll adapt it**: _________________________________________________

---

**Principle**: _____________________________

**Why**: _________________________________________________

**How we'll adapt it**: _________________________________________________

---

## Blockers and Risks

**What could prevent progress?**

1. _________________________________________________
2. _________________________________________________
3. _________________________________________________

**How will we mitigate?**

1. _________________________________________________
2. _________________________________________________
3. _________________________________________________

---

## Success Metrics

How will you know the architecture improved?

- [ ] Test suite runs in <30 seconds (was: _____s)
- [ ] Can explain domain logic without mentioning database (was: No / Yes)
- [ ] New feature takes <2 days (was: _____days)
- [ ] Team onboarding time <1 week (was: _____weeks)
- [ ] Error messages are specific (was: Generic)
- [ ] Business logic can be tested without mocks (was: No / Yes)
- [ ] Other: _________________________________________________

---

## Next Steps

1. **Share this audit** with your team
2. **Discuss the findings** - Do you agree?
3. **Prioritize the phases** - Start small
4. **Create migration plan** using `2-PLAN/MIGRATION_TEMPLATE.md`
5. **Execute Phase 1** - Build momentum

---

## Notes

Use this space for additional observations:

___________________________________________________________
___________________________________________________________
___________________________________________________________
___________________________________________________________
