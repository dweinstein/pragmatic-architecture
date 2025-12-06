# Architecture Philosophy: Why Pragmatism Matters

## The Core Belief

**Good architecture is the boring kind that lets you build features without fighting the code.**

Not the kind that wins awards. Not the kind that's academically pure. The kind that works in production, scales with your team, and doesn't break when requirements change.

---

## The Problem We Solve

You start a project. It works great. You move fast, add features quickly. Everything is in one place—models, database, HTTP handlers, business logic, all mixed together.

Then one of these happens:

1. **Testing becomes painful**
   - You want to test business logic
   - But it requires a database, network calls, specific configuration
   - Tests become brittle and slow
   - You test less, bugs increase

2. **The system becomes hard to understand**
   - New team member reads a function
   - It talks to the database, makes an API call, sends an email, and returns JSON
   - They don't know what order things happen
   - They're afraid to change anything

3. **You need a second interface**
   - Your HTTP API works great
   - Now you need a CLI tool, background jobs, webhooks
   - You copy-paste business logic across three places
   - Bug in one place? Fix it three times
   - Or forget to fix it and it only happens in production

4. **Changing infrastructure becomes expensive**
   - You want to add caching
   - But business logic is tightly coupled to the database
   - Adding cache means touching 50 files
   - That $5B project got very expensive

5. **Errors are silent**
   - A validation error returns the same as a network timeout
   - Your error handlers don't know how to respond
   - User sees "Something went wrong" instead of "Email already taken"
   - Support tickets flood in

---

## What Pragmatic Architecture Does

It separates your code into layers that each have one job:

```
┌─────────────────────────────────┐
│   HTTP, CLI, Jobs, Webhooks     │  ← Entry points (don't matter)
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Services (Orchestration)      │  ← Choreograph domain + effects
│   - Validate input format       │
│   - Call domain logic           │
│   - Call side effects           │
│   - Format response             │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Domain (Pure Logic)           │  ← Business logic (testable)
│   - Validate business rules     │
│   - Calculate results           │
│   - Decide next steps           │
│   NO I/O, NO NETWORK, NO TIME   │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Infrastructure (Adapters)     │  ← External interactions
│   - Database queries            │
│   - API calls                   │
│   - File operations             │
│   - Caching                     │
└─────────────────────────────────┘
```

Each layer has one job. Each layer is independently testable.

---

## Why This Helps

### Before (Mixed Concerns)

```elixir
def process_payment(order_id) do
  # What is this function's job?
  # - Get data from database? Yes.
  # - Validate business rules? Yes.
  # - Call external API? Yes.
  # - Send email? Yes.
  # - Update database? Yes.
  # - Parse response? Yes.

  # To test it, you need:
  # ✓ Test database with test data
  # ✓ Mock the payment API somehow
  # ✓ Mock email sending somehow
  # ✓ Set up complex fixtures
  # ✓ Wait for database calls
  # → Test takes 5 seconds
  # → Tests are brittle and slow
  # → People stop running tests

  order = Repo.get!(Order, order_id)
  charge_response = PaymentAPI.charge(order.card, order.total)
  Email.send_confirmation(order.user.email)
  Repo.update(order, %{status: :paid})
  {:ok, order}
end
```

### After (Separated Concerns)

```elixir
# Domain: Pure logic, testable without mocks
def charge_and_mark_paid(order, card_token, charge_amount) do
  with :ok <- validate_amount(charge_amount),
       :ok <- validate_card(card_token) do
    {:ok, %{status: :paid, charged_amount: charge_amount}}
  else
    {:error, reason} -> {:error, reason}
  end
end

# Service: Orchestrates domain + effects
def process_payment(order_id, order_repo, payment_api, email_service) do
  with order <- order_repo.get(order_id),
       {:ok, result} <- Domain.charge_and_mark_paid(order, order.card, order.total),
       {:ok, _} <- payment_api.charge(order.card, order.total),
       {:ok, _} <- email_service.send_confirmation(order.user.email),
       {:ok, updated} <- order_repo.update(order, result) do
    {:ok, updated}
  else
    {:error, reason} -> {:error, reason}
  end
end

# Test domain: 1 second, no mocks needed
test "validates amount" do
  assert {:error, :invalid_amount} = Domain.charge_and_mark_paid(..., ..., -100)
end

# Test service: Fast, minimal mocks
test "payment flow" do
  mocks = %{
    order_repo: MockOrderRepo.success(),
    payment_api: MockPaymentAPI.success(),
    email_service: MockEmailService.success()
  }
  {:ok, _} = process_payment(1, mocks.order_repo, mocks.payment_api, mocks.email_service)
end
```

---

## The Benefits

### 1. Testing is Cheap and Fast
- Domain tests: <1s, no setup, 100% isolation
- Service tests: 1-5s with mocks
- Integration tests: 5-30s with real database
- E2E tests: 30s-5m with real systems

You can run domain tests in parallel, get feedback in seconds.

### 2. Code is Easier to Understand
Each layer has one job. Read one layer at a time.

- "How do we validate email?" → Look at domain
- "How do we get orders from the database?" → Look at repository
- "How do we handle payment errors?" → Look at service

### 3. Reusing Code is Natural
Business logic lives in domain. Domain doesn't care how it's called.

```elixir
# CLI
CLI.run(args) do
  Domain.charge_and_mark_paid(...)
end

# HTTP API
defmodule API.PaymentController do
  def create(conn, params) do
    Domain.charge_and_mark_paid(...)
  end
end

# Background job
defmodule Jobs.ProcessPayment do
  def perform(order_id) do
    Domain.charge_and_mark_paid(...)
  end
end
```

Same logic. Three interfaces. One bug fix fixes all three.

### 4. Changing Infrastructure is Cheap
Want to add caching? Use a cache adapter.

```elixir
# Before
def get_user(user_id) do
  Repo.get(User, user_id)
end

# After
def get_user(user_id) do
  case Cache.get("user:#{user_id}") do
    {:ok, user} -> {:ok, user}
    :miss -> 
      {:ok, user} = Repo.get(User, user_id)
      Cache.put("user:#{user_id}", user)
      {:ok, user}
  end
end
```

Only the repository changed. Domain and services didn't move.

### 5. Errors are Clear
Different errors get different treatment.

```elixir
case process_payment(...) do
  {:error, :validation} ->
    # Bad input from user → return HTTP 400
    {:bad_request, "Invalid amount"}

  {:error, :domain} ->
    # Business rule violation → return HTTP 422
    {:unprocessable, "Insufficient funds"}

  {:error, :infrastructure} ->
    # Temporary issue → return HTTP 503, will retry
    {:service_unavailable, "Payment processor down, retrying..."}
end
```

Users get the right error message. Support gets the right context.

### 6. Growth Doesn't Mean Redesign
Add caching? New database? More services?

```
Monolith (Month 1)
└── Service + Domain + Repo

Add caching (Month 2)
└── Service + Domain + Repo + Cache Adapter

Add jobs (Month 3)
└── Service + Domain + Repo + Cache Adapter + Job Adapter

Split to microservices (Month 6)
├── User Service (Service + Domain + Repo)
├── Payment Service (Service + Domain + Repo)
└── Notification Service (Service + Domain + Repo)
```

Core architecture stays the same. Just add layers.

---

## The Cost

This approach isn't free. There are real costs:

### 1. More Code
You write more code. More files, more structure.

```
Before:
app/
  models/
  controllers/
  views/

After:
app/
  domain/          ← New
    user.ex
    payment.ex
  services/        ← New
    create_user.ex
    process_payment.ex
  adapters/        ← New
    postgres/
    payment_api.ex
  ports/           ← New
  http/
    controllers/
  jobs/
```

**Is it worth it?** Yes, when:
- Your team is >2 people
- Your codebase will live >6 months
- You care about code quality
- You want to test your logic

**Maybe not when:**
- You're hacking a prototype
- You have <5 functions
- You know the code will be thrown away

### 2. More Concepts
You need to understand: domain vs. service vs. adapter vs. port.

This adds cognitive load upfront. But it reduces cognitive load long-term (each concept is simpler, not everything is mixed together).

### 3. Slightly Slower
An extra layer of function calls might make code 5% slower.

**Is it worth it?** Almost always. You can optimize later if needed. You can't un-scramble an egg (un-mix a domain from I/O).

### 4. Team Knowledge Required
You and your team need to understand the pattern.

Spend 1 hour reading PRINCIPLES.md. Spend 2 hours looking at a working example. Then you're good.

---

## When NOT to Use This

Don't use pragmatic architecture for:

### Throwaway Code
- Experiments, spikes, one-off scripts
- You know it will be deleted
- Speed > quality

### Trivial Systems
- <10 functions total
- <100 lines of code
- No external interfaces

### Rapid Prototyping
- Learning a language
- Testing an idea
- "Does this even work?"

Once you graduate to "we're keeping this," introduce the architecture gradually.

---

## When to Use This

Use pragmatic architecture for:

### Production Systems
- Used by real users
- Lives >6 months
- Needs reliability

### Team Code
- >1 person working on it
- People will come and go
- Need to onboard new developers

### Long-Term Projects
- Roadmap is 1+ year
- Features will change
- Requirements will evolve

### Anything You Care About
- Code quality matters
- Testing matters
- Maintainability matters

---

## The Pragmatic Part

**Pragmatic** means "choosing the right tool for the job, not blindly following rules."

Examples:

1. **Add a service layer** when you have multiple entry points.
   If you only have HTTP? Maybe not yet.
   If you have HTTP + CLI + Jobs? Absolutely.

2. **Separate repositories** when database code gets annoying.
   If you have 3 functions hitting the database? Maybe not.
   If you have 50? Definitely.

3. **Add error categorization** when errors matter.
   For an internal tool? Maybe not.
   For a user-facing service? Absolutely.

The principles are guides. Apply them where they help most.

---

## Getting Started

Don't try to do all 12 principles at once.

### Phase 1: Foundation (Week 1-2)
- ✅ Principle #1: Separate domain from I/O
- ✅ Principle #5: Add a service layer
- ✅ Principle #8: Make it testable

This gives you the biggest bang for the buck.

### Phase 2: Robustness (Week 3-4)
- ✅ Principle #3: Categorize errors
- ✅ Principle #6: Isolate infrastructure
- ✅ Principle #4: Document data shapes

### Phase 3: Polish (Week 5+)
- ✅ Principle #7: Use ports/adapters
- ✅ Principle #9: Add observability
- ✅ Principle #2: Be explicit about effects
- ✅ Principle #10: Explicit concurrency
- ✅ Principle #11: Plan for growth
- ✅ Principle #12: Document trade-offs

Each phase builds on the last. Each makes your code a little better.

---

## Why We Made This Framework

We built a complex system (ex_ai_flows) and learned what architecture decisions matter in production.

We found that:
- Some principles are universally helpful
- Some need to be adapted to your language/framework
- Some need different emphasis for different team sizes
- Most teams solve the same problems repeatedly

So we documented the principles, created templates, and shared the framework.

This lets you skip the learning curve. You can adapt our hard-won knowledge to your codebase.

---

## The Bottom Line

**Good architecture is invisible.** You don't notice it until you don't have it.

With good architecture:
- Adding a feature is fast
- Bugs are easy to fix
- Tests run in seconds
- New people understand code quickly
- Changing infrastructure is boring (good boring)

Without it:
- Adding a feature is slow
- Bugs are mysterious and widespread
- Tests are slow and flaky
- New people are lost for weeks
- Changing anything breaks something else

Pragmatic architecture gets you the first column, without the academic overhead.

---

## Next Steps

1. **Read PRINCIPLES.md** - Understand each principle
2. **Look at examples** in `5-EXAMPLES/` - See how it works
3. **Assess your codebase** using `1-ASSESS/AUDIT_TEMPLATE.md`
4. **Plan your migration** using `2-PLAN/MIGRATION_TEMPLATE.md`
5. **Implement gradually** - Start small, build momentum

You don't have to do it all at once. Just start.
