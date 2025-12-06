# The 12 Principles of Pragmatic Architecture

These principles apply across languages, frameworks, and team sizes. Adapt them to your context.

---

## 1. Domain Logic is Independent

**Statement**: Business logic depends on nothing except data and other domain logic.

**Why it matters**:
- Easiest to test (no mocks, no external services)
- Easiest to understand (pure functions or simple objects)
- Easiest to reuse (no framework coupling)

**What it looks like**:
- ❌ Domain logic imports database libraries
- ❌ Domain logic makes network calls
- ❌ Domain logic reads configuration files
- ✅ Domain logic accepts all inputs as parameters
- ✅ Domain logic returns results, not side effects

**Language implementations**:
- **Elixir**: Pure functions in domain modules
- **Ruby**: Plain Ruby Objects (POROs) with no Rails dependencies
- **Python**: Dataclasses or simple classes with business methods
- **JavaScript**: Pure functions or classes without framework dependencies

---

## 2. Side Effects are Explicit

**Statement**: Code that interacts with the outside world (I/O, network, time, randomness) is isolated and explicit.

**Why it matters**:
- Code that calls "now()" is harder to test than code that accepts "now" as a parameter
- Prevents hidden dependencies
- Makes concurrency issues obvious

**What it looks like**:
- ❌ `def process(): timestamp = Time.now(); ...`
- ✅ `def process(timestamp): ...` (timestamp passed in)
- ❌ `user = get_user_from_api(id)` (inside domain)
- ✅ `user = api.get_user(id)` (api injected, called by service)

**Examples**:
- Database queries happen in repositories, not domain
- API calls happen in service layer, not domain
- Time and randomness are injected as parameters
- File reads/writes happen in adapters, not domain

---

## 3. Errors are Categorized

**Statement**: Different types of errors are distinguished and handled differently.

**Why it matters**:
- Validation errors → return to user with message
- Domain errors → log and notify team
- Infrastructure errors → retry or queue
- Different errors need different responses

**Error categories**:

| Category | Example | How to handle |
|----------|---------|---------------|
| Validation | Email format invalid | Return error to user |
| Domain | Insufficient funds | Return error to user (logic, not bad input) |
| Infrastructure | Database timeout | Retry or queue for later |
| Authorization | User lacks permission | Return 403 |
| External | Third-party API down | Retry exponentially |

**What it looks like**:

```elixir
# ❌ Generic errors
{:error, "Something went wrong"}

# ✅ Categorized errors
{:error, {:validation, "Email format invalid"}}
{:error, {:domain, :insufficient_funds}}
{:error, {:infrastructure, :database_timeout}}
{:error, {:unauthorized, "Must be admin"}}
```

---

## 4. Data Structures are Clear

**Statement**: Input/output data shapes are documented (types, schemas, examples).

**Why it matters**:
- Prevents silent bugs (passing wrong data)
- Makes contracts explicit
- Enables IDE autocomplete
- Catches errors at boundaries

**What it looks like**:

```elixir
# ❌ Unclear
def create_user(params) do
  # What fields are required?
  # What types?
  # What happens if validation fails?
end

# ✅ Clear
@doc """
Create a new user account.

## Parameters
- `name` (string, required): User's full name
- `email` (string, required): Valid email address
- `password` (string, required): At least 8 characters

## Returns
- `{:ok, user}`: User created with id, name, email, created_at
- `{:error, :invalid_email}`: Email format invalid
- `{:error, :weak_password}`: Password too short
- `{:error, :email_taken}`: Email already exists

## Examples
iex> create_user(%{name: "Alice", email: "alice@example.com", password: "secure123"})
{:ok, %User{id: 1, name: "Alice", email: "alice@example.com"}}

iex> create_user(%{email: "invalid", password: "short"})
{:error, :invalid_email}
"""
def create_user(params) do
  # implementation
end
```

**Implementation approaches**:
- **Elixir**: @type specs, Ecto schemas, detailed @doc
- **Ruby**: YARD documentation, attr_accessor clarity
- **Python**: Type hints, dataclass definitions, docstrings
- **JavaScript**: JSDoc comments, TypeScript types, or Zod schemas

---

## 5. Services Orchestrate, Domain Executes

**Statement**: Services handle request translation and choreography. Domain handles pure business logic.

**Why it matters**:
- Domain is independently testable
- Easy to change how operations are exposed (HTTP, CLI, Jobs, Webhooks)
- Enables multiple interfaces for same logic
- Clean separation of concerns

**What it looks like**:

```elixir
# Service layer (orchestration)
defmodule MyApp.Services.CreateUser do
  def execute(email, password, opts \\ []) do
    # Service concerns:
    # - Validate input format
    # - Call domain logic
    # - Handle domain errors
    # - Call side effects (send email, log, etc.)
    # - Return response to caller

    with {:ok, user} <- Domain.User.create(email, password),
         {:ok, _} <- Mailing.send_verification(user.email),
         {:ok, _} <- Logging.log_user_created(user) do
      {:ok, user}
    else
      {:error, reason} -> {:error, reason}
    end
  end
end

# Domain layer (pure logic)
defmodule MyApp.Domain.User do
  def create(email, password) do
    with :ok <- validate_email(email),
         :ok <- validate_password(password) do
      # Create user (no I/O)
      {:ok, %{id: generate_id(), email: email, password_hash: hash(password)}}
    else
      {:error, reason} -> {:error, reason}
    end
  end

  defp validate_email(email) do
    if valid_format?(email), do: :ok, else: {:error, :invalid_email}
  end

  defp validate_password(password) do
    if String.length(password) >= 8, do: :ok, else: {:error, :weak_password}
  end
end
```

**The boundary**:
- Everything above the service = outside world (HTTP, CLI, jobs)
- Service = translation layer (parse request → call domain → format response)
- Everything below domain = pure logic (no I/O)

---

## 6. Infrastructure is Isolated

**Statement**: Database, caching, APIs, and files are abstracted behind interfaces.

**Why it matters**:
- You can swap implementations without changing domain or services
- Test with mocks, deploy with real implementations
- Enables multi-database support, multi-cloud, etc.

**What it looks like**:

```elixir
# ❌ VIOLATION: Domain logic directly uses database
defmodule MyApp.Domain.User do
  def get_by_email(email) do
    Repo.get_by(User, email: email)  # ← Direct database
  end
end

# ✅ COMPLIANT: Database access hidden in adapter/repository
defmodule MyApp.Adapters.UserRepository do
  def get_by_email(email) do
    Repo.get_by(User, email: email)  # ← Database here
  end
end

defmodule MyApp.Services.AuthenticateUser do
  def execute(email, password, user_repo) do
    # Dependency injected
    user = user_repo.get_by_email(email)  # ← Generic interface
    # ...
  end
end
```

**What gets isolated**:
- Database queries (use repositories)
- API calls (use HTTP clients)
- File operations (use file adapters)
- Caching (use cache adapters)
- Email sending (use mailing adapters)

---

## 7. Ports Enable Swappable Implementations

**Statement**: Interfaces (behaviors, traits, protocols) define dependencies, not concrete implementations.

**Why it matters**:
- Test with mocks that implement the interface
- Deploy with real implementations
- Easy to add new implementations later

**What it looks like**:

```elixir
# Define port (interface/behavior)
defmodule MyApp.Ports.DataSource do
  @callback get_user(id :: integer) :: {:ok, map} | {:error, atom}
  @callback list_users() :: {:ok, [map]} | {:error, atom}
end

# Real implementation (PostgreSQL adapter)
defmodule MyApp.Adapters.PostgreSQL.UserRepository do
  @behaviour MyApp.Ports.DataSource

  def get_user(id) do
    {:ok, Repo.get(User, id)}
  end

  def list_users() do
    {:ok, Repo.all(User)}
  end
end

# Test mock
defmodule MyApp.Mocks.UserRepository do
  @behaviour MyApp.Ports.DataSource

  def get_user(1), do: {:ok, %{id: 1, name: "Alice"}}
  def get_user(_), do: {:error, :not_found}

  def list_users(), do: {:ok, [%{id: 1, name: "Alice"}]}
end

# Service accepts any implementation
defmodule MyApp.Services.GetUser do
  def execute(user_id, user_repo) do
    user_repo.get_user(user_id)
  end
end

# Usage
# Production
MyApp.Services.GetUser.execute(1, MyApp.Adapters.PostgreSQL.UserRepository)

# Test
MyApp.Services.GetUser.execute(1, MyApp.Mocks.UserRepository)
```

**Ports vs. Adapters**:
- **Port**: The interface (what the dependency looks like)
- **Adapter**: The implementation (how it works)

---

## 8. Testing Drives Design

**Statement**: Architecture is judged by how easily it can be tested without external services.

**Why it matters**:
- Good design = testable design
- Testable code is usually simpler and more modular
- Forces you to think about dependencies early

**What it looks like**:

```elixir
# ❌ HARD TO TEST: Mixed concerns
def process_payment(order_id) do
  order = Repo.get(Order, order_id)  # ← Database
  user = Repo.get(User, order.user_id)  # ← Database
  charge = PaymentAPI.charge(user.card, order.total)  # ← Network
  Email.send_confirmation(user.email, order)  # ← Network
  Repo.update(order, %{status: :paid})  # ← Database
  {:ok, order}
end

# ✅ EASY TO TEST: Separated concerns
def process_payment(order, user, payment_service, mailing_service, order_repo) do
  with {:ok, charge} <- payment_service.charge(user.card, order.total),
       {:ok, _} <- mailing_service.send_confirmation(user.email, order),
       {:ok, updated_order} <- order_repo.update(order, %{status: :paid}) do
    {:ok, updated_order}
  else
    {:error, reason} -> {:error, reason}
  end
end

# Test:
test "payment processing" do
  payment_service = Mocks.PaymentService.success()
  mailing_service = Mocks.MailingService.success()
  order_repo = Mocks.OrderRepository.success()

  result = process_payment(order, user, payment_service, mailing_service, order_repo)

  assert {:ok, _} = result
  assert payment_service.called?(:charge)
  assert mailing_service.called?(:send_confirmation)
  assert order_repo.called?(:update)
end
```

**Test categories**:
- **Unit tests** (60%): Domain logic, no external services
- **Integration tests** (30%): Services with mocked adapters
- **End-to-end tests** (10%): Full flow with real services

---

## 9. Observability is Built-In

**Statement**: Logging, monitoring, and tracing are part of design, not afterthought.

**Why it matters**:
- Production issues can't wait for code changes
- You need visibility into what's happening
- Enables debugging without source code changes

**What it looks like**:

```elixir
# ❌ MISSING OBSERVABILITY
def process_payment(order) do
  charge = PaymentAPI.charge(order)
  update_order(order, %{status: :paid})
  {:ok, order}
end

# ✅ OBSERVABLE
def process_payment(order) do
  Logger.info("Processing payment", %{order_id: order.id, amount: order.total})

  case PaymentAPI.charge(order) do
    {:ok, charge} ->
      Logger.info("Payment succeeded", %{
        order_id: order.id,
        charge_id: charge.id,
        amount: charge.amount
      })
      update_order(order, %{status: :paid})

    {:error, reason} ->
      Logger.error("Payment failed", %{
        order_id: order.id,
        reason: reason,
        retry: true
      })
      {:error, reason}
  end
end
```

**What to log**:
- Entry/exit of important functions
- User actions (account created, payment processed, etc.)
- Errors with context
- Performance metrics (duration, items processed)
- Infrastructure events (database down, API timeout)

---

## 10. Concurrency is Explicit

**Statement**: Concurrent operations are managed intentionally, not assumed to be sequential.

**Why it matters**:
- Prevents race conditions
- Prevents deadlocks
- Makes performance characteristics clear
- Enables horizontal scaling

**What it looks like**:

```elixir
# ❌ IMPLICIT CONCURRENCY: Unclear if this is fast
def process_batch(items) do
  Enum.each(items, fn item -> process_item(item) end)
end

# ✅ EXPLICIT CONCURRENCY: Clear what's happening
def process_batch(items) do
  items
  |> Task.async_stream(&process_item/1, timeout: :infinity, ordered: false)
  |> Enum.map(&elem(&1, 1))
end

# ✅ EXPLICIT SEQUENTIAL: Also clear
def process_batch_sequential(items) do
  Enum.map(items, &process_item/1)
end

# ✅ EXPLICIT PARALLEL: Very clear
def process_batch_parallel(items) do
  items
  |> Enum.chunk_every(10)
  |> Enum.map(&process_chunk_in_parallel/1)
  |> List.flatten()
end
```

**Explicit patterns**:
- Sequential: `Enum.map(items, func)`
- Concurrent: `Task.async_stream(items, func)` with explicit `max_concurrency`
- Parallel: Explicit chunking or actor models
- Locks: Named mutexes when shared state needed

---

## 11. Evolution Path is Clear

**Statement**: The architecture allows growth: from monolith to microservices, adding queues, caching, etc.

**Why it matters**:
- Growth doesn't require redesign
- Clear extension points for new features
- Don't paint yourself into a corner

**What it looks like**:

```
Day 1: Monolith
├── Service Layer
├── Domain Layer
└── Repository Layer

Week 4: Added Caching
├── Service Layer
├── Cache Adapter (new)
├── Domain Layer
└── Repository Layer

Month 2: Added Background Jobs
├── Service Layer
├── Job Adapter (new)
├── Cache Adapter
├── Domain Layer
└── Repository Layer

Month 6: Split to Microservices
├── User Service
│   ├── Service Layer
│   ├── Domain Layer
│   └── Repository Layer
└── Payment Service
    ├── Service Layer
    ├── Domain Layer
    └── Repository Layer
```

**Extension points**:
- New repositories (swap database)
- New adapters (add caching, queuing, etc.)
- New services (new APIs or entry points)
- New ports (add new external system)

---

## 12. Trade-Offs Are Explicit

**Statement**: Documentation explains why we chose this approach and what we sacrificed.

**Why it matters**:
- Future developers can extend intelligently
- Prevents undoing good decisions due to misunderstanding
- Honest about constraints

**What it looks like**:

```markdown
# Architecture Trade-Off: Service Layer

## Decision
We chose to add a service layer between HTTP handlers and domain logic.

## Benefits
- Domain is independently testable
- Easy to add new interfaces (CLI, jobs, webhooks)
- Errors are translated in one place
- Orchestration is explicit

## Costs
- Extra layer of indirection
- More boilerplate code (more files)
- Service logic must be learned separately
- 5-10% slower (negligible in practice)

## When to revisit
- If you have <5 services (might be overkill)
- If performance becomes critical (profile first)
- If team size drops to <2 people (might be too much)

## Alternatives considered
- No service layer (simpler but domain logic gets mixed)
- Generic service middleware (harder to customize per operation)
- Direct HTTP → Domain (tightly coupled, hard to test)

## Decision made on
2025-01-15 by [team]

## Next review
2025-07-15 (after first 3 months of production)
```

**Every major decision should document**:
- What we chose
- Why we chose it
- What we gained
- What we sacrificed
- When to reconsider
- Alternatives considered
- Date of decision
- Next review date

---

## Applying These Principles

### Step 1: Assess
For each principle, ask:
- How well does our codebase follow this?
- Where do we violate it?
- What's the cost of violation?

### Step 2: Prioritize
Which principles would help us most?
- Start with #1, #5, #8 (high impact, high leverage)
- Then #2, #3, #6 (foundation for others)
- Then #7, #4 (make explicit and testable)
- Finally #9, #10, #11, #12 (polish and growth)

### Step 3: Plan
For each principle:
- What would full compliance look like?
- What's the effort to get there?
- What's the value?
- Can we do it incrementally?

### Step 4: Execute
Small, focused changes per principle. Celebrate small wins.

---

## When to Break These Principles

These principles are guidelines, not laws. Break them when:

**Domain Logic Mixed with I/O**
- You're building a CLI tool (one-off, not reusable)
- You have <5 classes/modules (overhead > benefit)
- You're in spike/exploration mode (learning)

**Errors not Categorized**
- You're prototyping
- The error types are genuinely simple

**No Observability**
- The code is internal and runs quickly
- The code path has no failure modes

**Concurrency Assumed Sequential**
- You've profiled and I/O is not your bottleneck
- Concurrency adds more risk than it solves

**Extra Layer of Services**
- You have exactly one interface to the system
- You're in rapid prototyping mode

---

## Learn More

- **PHILOSOPHY.md** - Why these principles matter
- **ARCHITECTURE_MODEL.md** - How they fit together
- **3-IMPLEMENT/** - How to implement each pattern
- **4-LANGUAGE-SPECIFIC/** - Language-specific examples
- **5-EXAMPLES/** - Real projects using these principles
