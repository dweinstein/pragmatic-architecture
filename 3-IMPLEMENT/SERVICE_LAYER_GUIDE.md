# Service Layer Implementation Guide

How to build a service layer that orchestrates business logic and infrastructure.

## What is a Service?

A service is a use-case handler that:
- Takes a request (parameters, data)
- Validates the request using domain logic
- Coordinates domain operations with infrastructure
- Handles errors appropriately
- Returns a response

**Service ≠ Domain**: Domain has the business rules. Service orchestrates them.

---

## When to Create a Service

### Create a service when:
✅ You need to expose a use-case (e.g., "create user", "process payment")
✅ You'll call the same logic from multiple entry points (HTTP, CLI, jobs)
✅ Multiple steps need to happen together (with proper error handling)
✅ You need to coordinate domain + infrastructure

### Don't create a service when:
❌ It's just wrapping a single repository call
❌ There's no business logic involved
❌ You only have one entry point and won't add more

---

## Service Structure

### Naming Convention

Services describe the action being performed:

✅ `CreateUser`
✅ `AuthenticateUser`
✅ `ProcessPayment`
✅ `UpdateUserProfile`
✅ `CancelOrder`

❌ `UserService` (too vague)
❌ `UserOperations` (too vague)
❌ `UsersHandlerService` (too wordy)

### File Organization

```
services/
├── create_user.ex
├── authenticate_user.ex
├── update_user_profile.ex
├── process_payment.ex
├── cancel_order.ex
└── ...
```

Each service = one file = one use-case

---

## Service Anatomy

### Part 1: Module Setup

```elixir
defmodule MyApp.Services.CreateUser do
  @moduledoc """
  Service to create a new user account.
  
  Handles validation, domain logic, storage, and notification.
  """

  alias MyApp.Domain.User
  alias MyApp.Adapters
end
```

### Part 2: Public Interface

```elixir
@doc """
Create a new user account.

## Parameters
- `email` (string): User email address
- `password` (string): User password (min 8 chars)
- `user_repo` (module): Implements UserRepository behavior
- `mail_service` (module): Implements MailingService behavior

## Returns
- `{:ok, user}` - User created successfully
- `{:error, :invalid_email}` - Email format invalid
- `{:error, :weak_password}` - Password too short
- `{:error, :email_taken}` - Email already registered
- `{:error, :mailing_failed}` - Failed to send verification email

## Examples
    iex> CreateUser.execute("alice@example.com", "secure123", repo, mailer)
    {:ok, %{id: 1, email: "alice@example.com"}}

    iex> CreateUser.execute("invalid", "short", repo, mailer)
    {:error, :invalid_email}
"""
def execute(email, password, user_repo \\ Adapters.UserRepository, mail_service \\ Adapters.MailingService) do
  # implementation
end
```

### Part 3: Implementation Flow

```elixir
def execute(email, password, user_repo, mail_service) do
  with :ok <- validate_inputs(email, password),
       {:ok, _} <- check_email_not_taken(email, user_repo),
       password_hash = hash_password(password),
       user = build_user(email, password_hash),
       {:ok, stored_user} <- user_repo.create(user),
       {:ok, _} <- mail_service.send_verification(stored_user.email) do
    {:ok, stored_user}
  else
    {:error, reason} -> {:error, reason}
  end
end
```

---

## The 5 Steps of Service Implementation

### Step 1: Validate Input Format

Check that inputs are the right type and format (not business logic).

```elixir
defp validate_inputs(email, password) do
  with :ok <- validate_email_format(email),
       :ok <- validate_password_format(password) do
    :ok
  else
    {:error, reason} -> {:error, reason}
  end
end

defp validate_email_format(email) when is_binary(email) do
  if String.length(email) > 0, do: :ok, else: {:error, :invalid_email}
end

defp validate_password_format(password) when is_binary(password) do
  if String.length(password) > 0, do: :ok, else: {:error, :invalid_password}
end
```

**Or**: Delegate to domain if domain logic is involved.

### Step 2: Check Preconditions with Infrastructure

Look up existing data, check permissions, etc.

```elixir
defp check_email_not_taken(email, user_repo) do
  case user_repo.get_by_email(email) do
    {:ok, _user} -> {:error, :email_taken}
    {:error, :not_found} -> {:ok, nil}
  end
end
```

### Step 3: Call Domain Logic

Use domain to validate business rules and calculate results.

```elixir
defp validate_user(email, password) do
  with :ok <- Domain.User.validate_email(email),
       :ok <- Domain.User.validate_password(password) do
    :ok
  else
    {:error, reason} -> {:error, reason}
  end
end
```

### Step 4: Execute Infrastructure Changes

Save, update, delete data.

```elixir
defp save_user(user_data, user_repo) do
  user_repo.create(user_data)
end
```

### Step 5: Trigger Side Effects

Send emails, log events, queue jobs.

```elixir
defp send_verification_email(user, mail_service) do
  mail_service.send_verification(user.email)
end
```

---

## Error Handling

Services should translate errors appropriately.

### Error Categories

```
Error Type          | Source           | Response
─────────────────────────────────────────────────
Validation          | Input validation | Return to user
Domain              | Domain logic     | Return to user
Already exists      | Data check       | Return to user
Not found           | Data check       | Return to user
Infrastructure      | Database/API     | Retry or fail gracefully
Authorization       | Permission check | Return 403
```

### Error Handling Example

```elixir
def execute(email, password, user_repo, mail_service) do
  with :ok <- Domain.User.validate_email(email),
       :ok <- Domain.User.validate_password(password),
       {:ok, _} <- check_email_not_taken(email, user_repo),
       user = Domain.User.create(email, hash_password(password)),
       {:ok, stored} <- user_repo.create(user),
       {:ok, _} <- mail_service.send_verification(stored.email) do
    {:ok, stored}
  else
    # Domain errors - return as-is
    {:error, :invalid_email} -> {:error, :invalid_email}
    {:error, :weak_password} -> {:error, :weak_password}
    
    # Precondition violations
    {:error, :email_taken} -> {:error, :email_taken}
    
    # Infrastructure errors - let caller decide how to handle
    {:error, reason} -> {:error, reason}
  end
end
```

### Error Translation

If you need to change error types (rare):

```elixir
def execute(email, password, user_repo, mail_service) do
  with {:ok, user} <- create_user_in_repo(email, password, user_repo),
       :ok <- send_verification_email(user, mail_service) do
    {:ok, user}
  else
    {:error, :database_error} -> {:error, :server_error}
    {:error, :email_timeout} -> {:error, :mailing_failed}
    {:error, reason} -> {:error, reason}
  end
end
```

---

## Dependency Injection

Services should accept all external dependencies as parameters.

### Why Inject?

✅ **Testability**: Easy to pass mocks
✅ **Flexibility**: Can change implementation without changing service
✅ **Clarity**: Dependencies are explicit

### Pattern

```elixir
# Accept dependencies as parameters
def execute(email, password, user_repo \\ Adapters.UserRepository, mail_service \\ Adapters.MailingService) do
  # Use the injected dependencies
  user_repo.create(user)
  mail_service.send_verification(email)
end
```

### Usage

**In Production:**
```elixir
Services.CreateUser.execute(email, password)
# Uses default implementations
```

**In Tests:**
```elixir
Services.CreateUser.execute(
  email,
  password,
  MockUserRepository.new(),
  MockMailingService.new()
)
```

---

## Multi-Step Operations

When a service has multiple interdependent steps:

### Pattern 1: Sequential Steps

```elixir
def execute(order_id, payment_repo, order_repo, notification_service) do
  with {:ok, order} <- order_repo.get(order_id),
       :ok <- Domain.Order.validate_for_payment(order),
       {:ok, payment} <- process_payment(order, payment_repo),
       {:ok, _} <- order_repo.update(order, %{status: :paid, payment_id: payment.id}),
       :ok <- notification_service.send_payment_confirmation(order) do
    {:ok, order}
  else
    {:error, reason} -> {:error, reason}
  end
end

defp process_payment(order, payment_repo) do
  payment_data = %{
    order_id: order.id,
    amount: order.total,
    method: order.payment_method
  }
  payment_repo.charge(payment_data)
end
```

### Pattern 2: Parallel Steps (When Safe)

```elixir
def execute(user_id, user_repo, cache_service, notification_service) do
  with {:ok, user} <- user_repo.get(user_id) do
    # These don't depend on each other, run in parallel
    tasks = [
      Task.async(fn -> cache_service.invalidate_user(user_id) end),
      Task.async(fn -> notification_service.send_profile_updated(user) end)
    ]
    
    Task.await_many(tasks)
    {:ok, user}
  else
    {:error, reason} -> {:error, reason}
  end
end
```

---

## Transaction Handling

For multi-step operations that must succeed together:

### Option 1: Repository-Level Transaction

```elixir
def execute(order_id, payment_repo, order_repo) do
  Repo.transaction(fn ->
    with {:ok, order} <- order_repo.get(order_id),
         {:ok, payment} <- payment_repo.charge(order),
         {:ok, updated_order} <- order_repo.update(order, %{payment_id: payment.id}) do
      updated_order
    else
      {:error, reason} -> Repo.rollback(reason)
    end
  end)
end
```

### Option 2: Service-Level Rollback

```elixir
def execute(order_id, payment_repo, order_repo, refund_service) do
  with {:ok, order} <- order_repo.get(order_id),
       {:ok, payment} <- payment_repo.charge(order),
       {:ok, updated} <- order_repo.update(order, %{paid: true}) do
    {:ok, updated}
  else
    {:error, :charge_failed} -> {:error, :payment_failed}
    {:error, reason} ->
      # If update failed after charge, refund
      if payment_id = Map.get(order, :payment_id) do
        refund_service.refund(payment_id)
      end
      {:error, reason}
  end
end
```

---

## Common Patterns

### Pattern: Check Authorization

```elixir
def execute(resource_id, current_user, resource_repo) do
  with {:ok, resource} <- resource_repo.get(resource_id),
       :ok <- Domain.Authorization.check_owner(resource, current_user) do
    # Proceed with operation
  else
    {:error, :not_found} -> {:error, :not_found}
    {:error, :unauthorized} -> {:error, :unauthorized}
  end
end
```

### Pattern: List with Pagination

```elixir
def list(page \\ 1, per_page \\ 20, repo \\ Adapters.UserRepository) do
  offset = (page - 1) * per_page
  {:ok, repo.list(limit: per_page, offset: offset)}
end
```

### Pattern: Batch Operations

```elixir
def execute_batch(user_ids, action, repo \\ Adapters.UserRepository) do
  user_ids
  |> Task.async_stream(&execute_single(&1, action, repo), timeout: :infinity)
  |> Enum.map(&elem(&1, 1))
end

defp execute_single(user_id, action, repo) do
  with {:ok, user} <- repo.get(user_id),
       {:ok, updated} <- apply_action(user, action, repo) do
    {:ok, updated}
  else
    {:error, reason} -> {:error, user_id, reason}
  end
end
```

---

## Testing Services

### Test Structure

```elixir
defmodule MyApp.Services.CreateUserTest do
  use ExUnit.Case

  setup do
    user_repo = MockUserRepository.new()
    mail_service = MockMailingService.new()
    {:ok, user_repo: user_repo, mail_service: mail_service}
  end

  test "creates user with valid inputs", %{user_repo: repo, mail_service: mail} do
    repo |> MockUserRepository.expect(:get_by_email, {:error, :not_found})
    repo |> MockUserRepository.expect(:create, {:ok, %{id: 1, email: "alice@example.com"}})
    mail |> MockMailingService.expect(:send_verification, {:ok, nil})

    assert {:ok, user} = Services.CreateUser.execute("alice@example.com", "password123", repo, mail)
    assert user.email == "alice@example.com"
  end

  test "rejects invalid email", %{user_repo: repo, mail_service: mail} do
    assert {:error, :invalid_email} = Services.CreateUser.execute("invalid", "password123", repo, mail)
  end

  test "handles email already taken", %{user_repo: repo, mail_service: mail} do
    repo |> MockUserRepository.expect(:get_by_email, {:ok, %{id: 1, email: "alice@example.com"}})

    assert {:error, :email_taken} = Services.CreateUser.execute("alice@example.com", "password123", repo, mail)
  end

  test "handles mailing failure", %{user_repo: repo, mail_service: mail} do
    repo |> MockUserRepository.expect(:get_by_email, {:error, :not_found})
    repo |> MockUserRepository.expect(:create, {:ok, %{id: 1, email: "alice@example.com"}})
    mail |> MockMailingService.expect(:send_verification, {:error, :mailing_failed})

    assert {:error, :mailing_failed} = Services.CreateUser.execute("alice@example.com", "password123", repo, mail)
  end
end
```

### Test Guidelines

- **One assertion per test** (or closely related)
- **Test the interface**, not implementation
- **Use descriptive test names**
- **Setup mocks** with expected behavior
- **Test happy path** and **error paths**

---

## Anti-Patterns to Avoid

### ❌ Business Logic in Service

```elixir
# WRONG: Business logic in service
def execute(email, user_repo) do
  with {:ok, user} <- user_repo.get_by_email(email) do
    # Should be in domain
    has_premium = check_subscription_status(user)
    is_active = check_account_status(user)
    can_access = has_premium and is_active
    
    if can_access, do: {:ok, user}, else: {:error, :access_denied}
  end
end

# RIGHT: Business logic in domain
def execute(email, user_repo) do
  with {:ok, user} <- user_repo.get_by_email(email),
       :ok <- Domain.User.check_can_access(user) do
    {:ok, user}
  end
end
```

### ❌ Service Calling Service

```elixir
# WRONG: Service calling another service
def execute(user_id, user_repo, payment_repo) do
  with {:ok, user} <- user_repo.get(user_id),
       {:ok, payment} <- Services.ProcessPayment.execute(user, payment_repo) do
    {:ok, payment}
  end
end

# RIGHT: Services are independent, call domain
def execute(user_id, user_repo, payment_repo) do
  with {:ok, user} <- user_repo.get(user_id),
       {:ok, payment} <- payment_repo.create(user) do
    {:ok, payment}
  end
end
```

### ❌ Too Much Responsibility

```elixir
# WRONG: Doing everything
def execute(user_id, product_id, user_repo, product_repo, order_repo, payment_repo, email_service, cache_service) do
  # 8 responsibilities - split this!
end

# RIGHT: One use-case, focused
defmodule Services.CreateOrder do
  def execute(user_id, product_id, user_repo, product_repo, order_repo) do
    # Create the order
  end
end

defmodule Services.ProcessOrderPayment do
  def execute(order_id, payment_repo, refund_service) do
    # Process payment for existing order
  end
end

defmodule Services.NotifyOrderCreated do
  def execute(order_id, order_repo, email_service) do
    # Send notifications
  end
end
```

---

## Summary

A good service:
- ✅ Has one clear purpose (one use-case)
- ✅ Validates inputs (delegates to domain)
- ✅ Coordinates domain + infrastructure
- ✅ Handles errors appropriately
- ✅ Accepts dependencies as parameters
- ✅ Is easily testable with mocks
- ✅ Is clearly documented
- ✅ Returns consistent response types

A service is the sweet spot between:
- **Too low-level**: Raw database calls
- **Too high-level**: Business logic in HTTP handler

It orchestrates, doesn't execute. Domain executes, service choreographs.
