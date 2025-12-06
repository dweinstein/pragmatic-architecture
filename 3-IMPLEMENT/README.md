# Implementation Guides

Step-by-step guides for implementing the patterns that make pragmatic architecture work.

## Quick Navigation

| Guide | Purpose | Time | For |
|-------|---------|------|-----|
| **PATTERNS.md** | The 4 core patterns | 20 min | Understanding architecture |
| **SERVICE_LAYER_GUIDE.md** | How to build services | 30 min | Orchestration & coordination |
| **REPOSITORY_PATTERN.md** | How to build repositories | 25 min | Data access abstraction |
| **PORTS_ADAPTERS_GUIDE.md** | How to define ports & adapters | 25 min | Testability & swapping |
| **TESTING_STRATEGY.md** | How to test comprehensively | 30 min | Building test suites |

---

## Reading Path

### For Beginners (Complete Understanding)

1. **PATTERNS.md** (20 min)
   - Learn the 4 core patterns
   - See how they fit together
   - Understand the complete flow

2. **SERVICE_LAYER_GUIDE.md** (30 min)
   - Learn how to build services
   - Understand orchestration
   - See error handling patterns

3. **REPOSITORY_PATTERN.md** (25 min)
   - Learn data access abstraction
   - Understand port definition
   - See testing with mocks

4. **PORTS_ADAPTERS_GUIDE.md** (25 min)
   - Learn interface design
   - Understand port & adapter pattern
   - Learn wiring strategies

5. **TESTING_STRATEGY.md** (30 min)
   - Learn testing pyramid
   - Understand mocking strategies
   - Learn coverage targets

**Total Time**: 2.5 hours for complete understanding

### For Experts (Reference)

Skip to the section you need:
- Building a service? → SERVICE_LAYER_GUIDE.md
- Creating data access? → REPOSITORY_PATTERN.md
- Defining interfaces? → PORTS_ADAPTERS_GUIDE.md
- Writing tests? → TESTING_STRATEGY.md
- Quick reference? → PATTERNS.md

---

## The 4 Core Patterns

### 1. Pure Domain Logic

**What**: Business logic that has no side effects

**Where**: `domain/` directory

**Testable**: Yes, without mocks

**Example**:
```elixir
defmodule Domain.User do
  def validate_email(email) do
    if String.contains?(email, "@") do
      :ok
    else
      {:error, :invalid_email}
    end
  end
end
```

**See**: PATTERNS.md → Pattern 1

---

### 2. Service Layer

**What**: Orchestration layer that coordinates domain + infrastructure

**Where**: `services/` directory

**Testable**: Yes, with mocked infrastructure

**Example**:
```elixir
defmodule Services.CreateUser do
  def execute(email, password, user_repo, mail_service) do
    with :ok <- Domain.User.validate_email(email),
         {:ok, user} <- user_repo.create(%{email: email, password: password}),
         :ok <- mail_service.send_verification(user.email) do
      {:ok, user}
    else
      {:error, reason} -> {:error, reason}
    end
  end
end
```

**See**: SERVICE_LAYER_GUIDE.md

---

### 3. Repository

**What**: Data access abstraction that hides the database

**Where**: `adapters/` directory

**Testable**: Yes, with integration tests or mocks

**Example**:
```elixir
defmodule Adapters.UserRepository do
  @behaviour Ports.UserRepository

  def get(id) do
    case Repo.get(User, id) do
      nil -> {:error, :not_found}
      user -> {:ok, format_user(user)}
    end
  end
end
```

**See**: REPOSITORY_PATTERN.md

---

### 4. Port (Interface)

**What**: Interface that defines what something should do

**Where**: `ports/` directory

**Testable**: Yes, with adapter implementations

**Example**:
```elixir
defmodule Ports.UserRepository do
  @callback get(id :: integer) :: {:ok, map} | {:error, atom}
  @callback create(data :: map) :: {:ok, map} | {:error, atom}
end
```

**See**: PORTS_ADAPTERS_GUIDE.md

---

## Common Questions

### Q: In What Order Do I Implement These?

**A**: For a new service:

1. Start with **domain logic** (pure functions)
2. Add **repository** (data access)
3. Add **service** (orchestration)
4. Define **port** (interface)
5. Add **tests** (verify everything works)

### Q: Do I Need All 4 Patterns?

**A**: It depends on complexity:

- **Simple operation** (just fetch and return): Repository + Domain
- **Medium complexity** (multiple steps): Service + Repository + Domain
- **Complex operation** (many dependencies): Port + Service + Repository + Domain

### Q: What's the Relationship Between Them?

**A**: Flow:

```
HTTP Request
    ↓
Service (orchestrates)
    ↓
Domain (pure logic) + Repository (data) + Port (dependency)
    ↓
Database
```

Service calls Domain for logic.
Service calls Repository (via Port) for data.
Domain never calls Service or Repository.
Repository implements Port interface.

### Q: How Do I Test Each One?

**A**: Testing by layer:

| Layer | How | Mocks |
|-------|-----|-------|
| Domain | Direct call | None |
| Service | Call with mocked repo | All external |
| Repository | Integration test | Real DB |
| Port | Test each implementation | None |

**See**: TESTING_STRATEGY.md

---

## Pattern Decision Tree

**Do you need pure, testable logic?**
→ Use **Domain** pattern

**Do you need to orchestrate multiple steps?**
→ Use **Service** pattern

**Do you need to access data?**
→ Use **Repository** pattern

**Do you need to swap implementations or test with mocks?**
→ Use **Port** pattern

---

## File Organization

Recommended directory structure:

```
lib/my_app/
├── domain/                    # Pure business logic
│   ├── user.ex
│   ├── order.ex
│   └── ...
├── services/                  # Orchestration
│   ├── create_user.ex
│   ├── create_order.ex
│   └── ...
├── adapters/                  # Data access & external services
│   ├── user_repository.ex
│   ├── order_repository.ex
│   └── ...
└── ports/                     # Interfaces
    ├── user_repository.ex
    └── ...
```

Test structure mirrors source:

```
test/
├── domain/                    # Unit tests
├── services/                  # Integration tests
├── adapters/                  # Integration tests
└── support/
    └── mocks/               # Mock implementations
```

---

## Best Practices Summary

### Domain Layer
- ✅ Pure functions
- ✅ No side effects
- ✅ Takes all inputs as parameters
- ✅ Returns all outputs as return values
- ❌ No I/O, network, time dependencies

### Service Layer
- ✅ Orchestrates domain + infrastructure
- ✅ Dependency injects everything
- ✅ Handles errors appropriately
- ✅ One use-case per service
- ❌ No business logic
- ❌ No calling other services

### Repository Layer
- ✅ Hides database details
- ✅ Implements port interface
- ✅ Consistent error types
- ✅ Returns plain maps
- ❌ No business logic
- ❌ No calling services

### Port Layer
- ✅ Clear, focused interface
- ✅ Well-documented callbacks
- ✅ Consistent error types
- ✅ Language-agnostic
- ❌ No implementation
- ❌ No assumptions about how

### Testing
- ✅ 60% unit tests (domain, fast)
- ✅ 30% integration tests (service + repo with mocks)
- ✅ 10% E2E tests (full flow)
- ✅ Mocks for external dependencies
- ✅ One thing per test
- ❌ No database in unit tests
- ❌ No external services in unit tests

---

## Anti-Patterns to Avoid

❌ **Business logic in service**
- Move to domain

❌ **I/O in domain**
- Inject dependencies

❌ **Service calling service**
- Services are independent

❌ **Direct database access in domain**
- Use repositories

❌ **Adapter without port**
- Define interface first

❌ **Tests with real dependencies**
- Mock everything external

---

## Practical Example: Create Order

### Domain Logic

```elixir
defmodule Domain.Order do
  def validate_items(items) do
    if length(items) > 0, do: :ok, else: {:error, :no_items}
  end

  def calculate_total(items) do
    Enum.reduce(items, 0, fn item, acc ->
      acc + (item.price * item.quantity)
    end)
  end
end
```

### Repository Port

```elixir
defmodule Ports.OrderRepository do
  @callback create(data :: map) :: {:ok, map} | {:error, atom}
  @callback get(id :: integer) :: {:ok, map} | {:error, atom}
end
```

### Repository Implementation

```elixir
defmodule Adapters.OrderRepository do
  @behaviour Ports.OrderRepository

  def create(data) do
    case Repo.insert(%Order{} |> Order.changeset(data)) do
      {:ok, order} -> {:ok, format_order(order)}
      {:error, _} -> {:error, :database_error}
    end
  end

  def get(id) do
    case Repo.get(Order, id) do
      nil -> {:error, :not_found}
      order -> {:ok, format_order(order)}
    end
  end
end
```

### Service

```elixir
defmodule Services.CreateOrder do
  def execute(user_id, items, order_repo) do
    with :ok <- Domain.Order.validate_items(items),
         total = Domain.Order.calculate_total(items),
         {:ok, order} <- order_repo.create(%{
           user_id: user_id,
           items: items,
           total: total
         }) do
      {:ok, order}
    else
      {:error, reason} -> {:error, reason}
    end
  end
end
```

### Test

```elixir
defmodule Services.CreateOrderTest do
  use ExUnit.Case

  test "creates order with valid items" do
    order_repo = Mocks.OrderRepository.new()

    {:ok, order} = Services.CreateOrder.execute(
      1,
      [%{price: 10.00, quantity: 2}],
      order_repo
    )

    assert order.total == 20.00
  end
end
```

---

## Next Steps

1. **Read** the guides in order (2.5 hours)
2. **Understand** each pattern and why it matters
3. **Start small**: Apply to one feature
4. **Gradually scale**: Use patterns on more features
5. **Iterate**: Refine as you learn what works

---

## Additional Resources

**Within this framework**:
- `0-CORE/PRINCIPLES.md` - What the principles are
- `0-CORE/PHILOSOPHY.md` - Why this approach matters
- `QUICK_REFERENCE.md` - 5-minute summary
- `FAQ.md` - Common questions

**External resources**:
- "Clean Architecture" by Robert C. Martin
- "Domain-Driven Design" by Eric Evans
- "Hexagonal Architecture" by Alistair Cockburn

---

## Summary

These 5 guides provide everything you need to implement pragmatic architecture:

1. **PATTERNS.md** - The 4 patterns explained
2. **SERVICE_LAYER_GUIDE.md** - How to orchestrate
3. **REPOSITORY_PATTERN.md** - How to abstract data
4. **PORTS_ADAPTERS_GUIDE.md** - How to enable testing
5. **TESTING_STRATEGY.md** - How to test everything

Together, they cover:
- Why each pattern matters
- How to implement it
- How to test it
- Common patterns
- Anti-patterns to avoid

Use them as references as you build your architecture. The patterns are universal—adapt them to your language and framework.

Good luck. 🚀
