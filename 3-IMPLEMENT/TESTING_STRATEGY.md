# Testing Strategy: Building Testable Architecture

How to structure code for maximum testability and build a comprehensive test suite.

---

## The Testing Pyramid

```
                    △
                   /|\
                  / | \
                 /  |  \     E2E Tests (5-10%)
                /   |   \    - Full system
               /    |    \   - Real databases
              /     |     \  - Real external services
             /      |      \ - Slow (minutes)
            /───────┼───────\
           /        |        \
          /         |         \
         /          |          \   Integration Tests (20-30%)
        /           |           \  - Multiple layers
       /            |            \ - Real DB, mocked externals
      /             |             \ - Moderate speed (seconds)
     /              |              \
    /───────────────┼───────────────\
   /                |                \
  /                 |                 \
 /                  |                  \
/___________________┼___________________\
    Unit Tests (60-70%)
    - Single layer
    - No external dependencies
    - Pure functions or mocks
    - Fast (milliseconds)
```

---

## Test Categories

### 1. Unit Tests (60-70% of tests)

**What**: Test a single unit in isolation

**Coverage**: Domain logic, service orchestration, adapter contracts

**Speed**: <100ms each, run in parallel

**Setup**: None or minimal

**Example**:

```elixir
defmodule MyApp.Domain.UserTest do
  use ExUnit.Case

  test "validates valid email" do
    assert :ok = Domain.User.validate_email("alice@example.com")
  end

  test "rejects invalid email" do
    assert {:error, :invalid_email} = Domain.User.validate_email("not-an-email")
  end
end

# Run: mix test test/domain/
# Speed: <100ms total
```

### 2. Integration Tests (20-30% of tests)

**What**: Test multiple layers working together

**Coverage**: Services with mocked infrastructure, repositories with real DB

**Speed**: 1-10 seconds each

**Setup**: Database transaction, mock setup

**Example**:

```elixir
defmodule MyApp.Services.CreateUserTest do
  use ExUnit.Case

  setup do
    # Mock dependencies
    user_repo = MockUserRepository.new()
    mail_service = MockMailingService.new()
    {:ok, user_repo: user_repo, mail_service: mail_service}
  end

  test "creates user and sends email", %{user_repo: repo, mail_service: mail} do
    repo |> MockUserRepository.expect(:get_by_email, {:error, :not_found})
    repo |> MockUserRepository.expect(:create, {:ok, %{id: 1, email: "alice@example.com"}})
    mail |> MockMailingService.expect(:send_verification, {:ok, nil})

    assert {:ok, user} = Services.CreateUser.execute("alice@example.com", "pass123", repo, mail)
    assert user.email == "alice@example.com"
  end
end

# Run: mix test test/services/
# Speed: 1-5 seconds total
```

### 3. End-to-End Tests (5-10% of tests)

**What**: Test complete user flows

**Coverage**: HTTP request → database → HTTP response

**Speed**: 1-5 seconds each (but slow compared to others)

**Setup**: Full system setup, real dependencies

**Example**:

```elixir
defmodule MyApp.API.UserControllerTest do
  use MyAppWeb.ConnCase

  test "POST /api/users creates new user", %{conn: conn} do
    {:ok, _} = start_supervised({Database, []})

    response = post(conn, "/api/users", %{
      email: "alice@example.com",
      password: "securepass"
    })

    assert response.status == 201
    assert response.body["email"] == "alice@example.com"

    # Verify in database
    user = Repo.get_by(User, email: "alice@example.com")
    assert user.email == "alice@example.com"
  end
end

# Run: mix test test/integration/
# Speed: 30-60 seconds for full suite
```

---

## What Each Layer Tests

### Domain Layer Tests

Test pure business logic in isolation.

```elixir
# No setup, no mocks, no dependencies
defmodule MyApp.Domain.OrderTest do
  use ExUnit.Case

  describe "calculate_total" do
    test "calculates total with items" do
      order = %{
        items: [
          %{price: 10.00, quantity: 2},
          %{price: 5.00, quantity: 1}
        ]
      }

      total = Domain.Order.calculate_total(order)
      assert total == 25.00
    end

    test "applies discount correctly" do
      order = %{
        items: [%{price: 100.00, quantity: 1}],
        discount_percent: 10
      }

      total = Domain.Order.calculate_total(order)
      assert total == 90.00
    end
  end
end
```

**Characteristics**:
- ✅ No database
- ✅ No HTTP
- ✅ No external services
- ✅ Pure input → output
- ✅ Fast (<10ms each)

### Service Layer Tests

Test orchestration with mocked infrastructure.

```elixir
defmodule MyApp.Services.CreateOrderTest do
  use ExUnit.Case

  setup do
    order_repo = MockOrderRepository.new()
    item_repo = MockItemRepository.new()
    payment_service = MockPaymentService.new()
    {:ok, order_repo: order_repo, item_repo: item_repo, payment_service: payment_service}
  end

  test "creates order and processes payment", %{order_repo: repo, payment_service: pmt} do
    # Setup mocks
    repo |> MockOrderRepository.expect(:create, {:ok, %{id: 1}})
    pmt |> MockPaymentService.expect(:charge, {:ok, %{id: "charge_123"}})

    # Execute service
    assert {:ok, order} = Services.CreateOrder.execute(
      %{items: [...]},
      repo,
      pmt
    )

    # Verify
    assert order.id == 1
  end
end
```

**Characteristics**:
- ✅ No real database
- ✅ No real external services
- ✅ Mocked infrastructure
- ✅ Tests orchestration logic
- ✅ Moderate speed (1-5ms each)

### Repository Tests

Test data access with real database.

```elixir
defmodule MyApp.Adapters.OrderRepositoryTest do
  use MyApp.DataCase  # Provides DB transaction

  test "creates order in database" do
    {:ok, order} = Adapters.OrderRepository.create(%{
      user_id: 1,
      total: 100.00
    })

    assert order.id is not nil
    assert order.total == 100.00

    # Verify in DB
    db_order = Repo.get(Order, order.id)
    assert db_order.total == 100.00
  end
end
```

**Characteristics**:
- ✅ Real database (transaction for cleanup)
- ✅ Tests database access
- ✅ Verifies DB constraints
- ✅ Slower than unit tests (10-100ms)

### Controller/HTTP Tests

Test HTTP layer with mocked services.

```elixir
defmodule MyApp.API.OrderControllerTest do
  use MyAppWeb.ConnCase

  test "POST /api/orders creates order", %{conn: conn} do
    # Each test can mock services differently
    expect(MockOrderService, :create, fn _params ->
      {:ok, %{id: 1, total: 100.00}}
    end)

    response = post(conn, "/api/orders", %{items: [...]})

    assert response.status == 201
    assert response.body["id"] == 1
  end
end
```

**Characteristics**:
- ✅ Tests HTTP request/response
- ✅ Mocked business logic
- ✅ Tests JSON serialization
- ✅ Tests routing

---

## Testing Best Practices

### 1. Test One Thing Per Test

```elixir
# ❌ WRONG: Tests multiple things
test "creates user, sends email, and logs event" do
  {:ok, user} = Services.CreateUser.execute(...)
  # 3 assertions, 3 behaviors
  assert user is not nil
  assert email_sent? == true
  assert log_entry? == true
end

# ✅ RIGHT: Tests one behavior
test "creates user with valid email" do
  {:ok, user} = Services.CreateUser.execute(...)
  assert user.email == "alice@example.com"
end

test "sends verification email after user creation" do
  {:ok, _user} = Services.CreateUser.execute(...)
  assert email_sent? == true
end
```

### 2. Use Descriptive Test Names

```elixir
# ❌ Unclear
test "validation" do ... end

# ✅ Clear
test "rejects email without @ symbol" do ... end
test "rejects password shorter than 8 characters" do ... end
test "accepts valid email and password combination" do ... end
```

### 3. Arrange-Act-Assert Pattern

```elixir
test "updates user email" do
  # Arrange: Setup test data
  {:ok, user} = UserRepository.create(%{email: "old@example.com"})

  # Act: Perform the action
  {:ok, updated} = Services.UpdateUserEmail.execute(
    user.id,
    "new@example.com",
    MockUserRepository.new()
  )

  # Assert: Verify the result
  assert updated.email == "new@example.com"
end
```

### 4. DRY with Fixtures and Factories

```elixir
defmodule MyApp.Factory do
  def build_user(overrides \\ %{}) do
    Map.merge(%{
      email: "alice@example.com",
      password_hash: "hashed",
      created_at: DateTime.utc_now()
    }, overrides)
  end

  def create_user!(overrides \\ %{}) do
    {:ok, user} = UserRepository.create(build_user(overrides))
    user
  end
end

# Usage
test "creates order for user" do
  user = Factory.create_user!(email: "bob@example.com")
  {:ok, order} = OrderService.create(%{user_id: user.id}, MockOrderRepo.new())
  assert order.user_id == user.id
end
```

### 5. Test Error Cases

```elixir
test "rejects invalid email" do
  {:error, :invalid_email} = Services.CreateUser.execute("invalid", "password123", repo, mail)
end

test "rejects already taken email" do
  repo |> MockUserRepository.expect(:get_by_email, {:ok, %{id: 1}})
  {:error, :email_taken} = Services.CreateUser.execute("alice@example.com", "password123", repo, mail)
end

test "handles infrastructure failure gracefully" do
  mail |> MockMailingService.expect(:send_verification, {:error, :mailing_failed})
  {:error, :mailing_failed} = Services.CreateUser.execute("alice@example.com", "password123", repo, mail)
end
```

### 6. Test Boundaries, Not Implementation

```elixir
# ❌ WRONG: Tests implementation details
test "uses Ecto.changeset" do
  changeset = User.changeset(%User{}, %{email: "alice@example.com"})
  assert changeset.valid? == true
end

# ✅ RIGHT: Tests behavior
test "validates email format" do
  assert :ok = Domain.User.validate_email("alice@example.com")
  assert {:error, :invalid_email} = Domain.User.validate_email("invalid")
end
```

---

## Mocking Strategies

### Strategy 1: Mock Modules

```elixir
defmodule MockUserRepository do
  def create(data) do
    {:ok, Map.merge(data, %{id: generate_id()})}
  end

  def get_by_email(email) do
    case email do
      "exists@example.com" -> {:ok, %{id: 1, email: email}}
      _ -> {:error, :not_found}
    end
  end

  defp generate_id, do: System.unique_integer([:positive])
end
```

### Strategy 2: Mock with Expectations (Mox)

```elixir
Mox.defmock(MockUserRepository, for: MyApp.Ports.UserRepository)

test "creates user" do
  MockUserRepository
  |> expect(:get_by_email, fn "alice@example.com" -> {:error, :not_found} end)
  |> expect(:create, fn data -> {:ok, Map.put(data, :id, 1)} end)

  {:ok, user} = Services.CreateUser.execute("alice@example.com", "pass", MockUserRepository)
  assert user.id == 1
end
```

### Strategy 3: In-Memory Agent

```elixir
defmodule InMemoryRepository do
  def new do
    Agent.start_link(fn -> %{} end)
  end

  def create(agent, data) do
    user = Map.put(data, :id, generate_id())
    Agent.update(agent, &Map.put(&1, user.id, user))
    {:ok, user}
  end

  def get(agent, id) do
    case Agent.get(agent, &Map.get(&1, id)) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  defp generate_id, do: System.unique_integer([:positive])
end
```

---

## Coverage Targets

| Layer | Target | How to Measure |
|-------|--------|----------------|
| Domain | 90-100% | All validation rules, calculations |
| Service | 80-90% | All use-cases, error paths |
| Repository | 70-80% | CRUD operations, error cases |
| Controller | 60-70% | Happy path, common errors |
| **Total** | **70-80%** | Mix.Tasks.Test.Coverage |

---

## Running Tests

### Run All Tests

```bash
mix test
```

### Run Specific Test File

```bash
mix test test/domain/user_test.exs
```

### Run Single Test

```bash
mix test test/domain/user_test.exs:5
```

### Run with Coverage

```bash
mix test --cover
```

### Run Tests Matching Pattern

```bash
mix test --only tag:slow
```

### Run Failed Tests Only

```bash
mix test --failed
```

---

## Test Organization

### Directory Structure

```
test/
├── domain/                    # Unit tests
│   ├── user_test.exs
│   ├── order_test.exs
│   └── payment_test.exs
│
├── services/                  # Integration tests
│   ├── create_user_test.exs
│   ├── create_order_test.exs
│   └── process_payment_test.exs
│
├── adapters/                  # Repository integration tests
│   ├── user_repository_test.exs
│   ├── order_repository_test.exs
│   └── ...
│
├── controllers/               # HTTP tests
│   ├── user_controller_test.exs
│   ├── order_controller_test.exs
│   └── ...
│
├── integration/               # Full end-to-end tests
│   ├── create_order_flow_test.exs
│   └── ...
│
└── support/                   # Test helpers
    ├── factory.exs
    ├── data_case.ex
    └── mocks/
        ├── user_repository.ex
        ├── order_repository.ex
        └── ...
```

---

## Continuous Integration

### Example CI Config

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      - uses: erlef/setup-elixir@v1
        with:
          elixir-version: 1.14
          otp-version: 25
      
      - run: mix deps.get
      - run: mix test
      - run: mix test --cover
```

---

## Anti-Patterns

### ❌ Slow Tests

```elixir
# WRONG: Test hits real API
test "sends email" do
  Services.SendEmail.execute("alice@example.com")
  # Slow, flaky, depends on external service
end

# RIGHT: Test uses mock
test "sends email" do
  Services.SendEmail.execute("alice@example.com", MockMailService)
  # Fast, reliable, no dependencies
end
```

### ❌ Database in Unit Tests

```elixir
# WRONG: Domain test uses database
test "validates email" do
  {:ok, user} = Repo.insert(%User{email: "alice@example.com"})
  # Slow, requires database, too many dependencies
end

# RIGHT: Domain test is pure
test "validates email" do
  assert :ok = Domain.User.validate_email("alice@example.com")
  # Fast, no setup, no dependencies
end
```

### ❌ Overly Specific Assertions

```elixir
# WRONG: Tests implementation details
test "creates user" do
  {:ok, user} = UserService.create(...)
  assert user.created_at |> DateTime.to_unix() |> trunc() == trunc(DateTime.utc_now() |> DateTime.to_unix())
end

# RIGHT: Tests behavior
test "creates user" do
  {:ok, user} = UserService.create(...)
  assert user.created_at is not nil
end
```

---

## Summary

Good testing:
- ✅ Tests behavior, not implementation
- ✅ Is fast (domain tests <100ms)
- ✅ Has minimal setup
- ✅ Covers happy path AND error cases
- ✅ Uses mocks for external services
- ✅ Follows pyramid (more unit, fewer E2E)
- ✅ Is clear and maintainable

Pragmatic testing:
- ✅ 60-70% unit tests (domain)
- ✅ 20-30% integration tests (services)
- ✅ 5-10% E2E tests (full flow)
- ✅ 70-80% coverage target
- ✅ Runs in < 1 minute
- ✅ Tests what matters, not what doesn't

Test your architecture into existence.
