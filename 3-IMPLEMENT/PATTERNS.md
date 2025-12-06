# Core Patterns: Service, Domain, Repository, Port

This guide shows the core patterns that make pragmatic architecture work.

## The Architecture Layers

```
┌────────────────────────────────────┐
│  HTTP Handlers / CLI / Jobs        │  ← Entry points
└────────────────┬───────────────────┘
                 │
┌────────────────▼───────────────────┐
│  Service Layer                     │  ← Orchestration
│  - Parse requests                  │
│  - Call domain logic               │
│  - Call infrastructure             │
│  - Format responses                │
└────────────────┬───────────────────┘
                 │
┌────────────────▼───────────────────┐
│  Domain Layer                      │  ← Pure business logic
│  - Validate rules                  │
│  - Calculate results               │
│  - Make decisions                  │
│  NO I/O, NO SIDE EFFECTS           │
└────────────────┬───────────────────┘
                 │
┌────────────────▼───────────────────┐
│  Infrastructure/Adapters           │  ← External interactions
│  - Repositories (database)         │
│  - API clients                     │
│  - File operations                 │
│  - Caching                         │
└────────────────────────────────────┘
```

---

## Pattern 1: Pure Domain Logic

### What It Is

Functions or classes that:
- Take input as parameters
- Return output as return values
- Have no side effects (no I/O, no time dependencies, no randomness)
- Test instantly, need no setup
- Describe what the system does, not how it does it

### Why It Matters

- **Testable**: No need for database, network, mocks
- **Reusable**: Works from any entry point
- **Understandable**: Clear inputs → clear outputs
- **Maintainable**: Changes are isolated
- **Debuggable**: No hidden state or effects

### Pattern Structure

```
domain/
├── user.ex              # User domain logic
├── order.ex             # Order domain logic
├── payment.ex           # Payment domain logic
└── errors.ex            # Domain error types
```

### Example: User Domain (Elixir)

```elixir
defmodule MyApp.Domain.User do
  @doc """
  Validates user email format.
  
  Returns :ok if valid, {:error, :invalid_email} if not.
  Takes email as parameter (no I/O, no side effects).
  """
  def validate_email(email) do
    if String.contains?(email, "@") and String.contains?(email, ".") do
      :ok
    else
      {:error, :invalid_email}
    end
  end

  @doc """
  Validates password strength.
  
  Returns :ok if valid, {:error, :weak_password} if not.
  """
  def validate_password(password) do
    if String.length(password) >= 8 do
      :ok
    else
      {:error, :weak_password}
    end
  end

  @doc """
  Creates a user record (no I/O, just data structure).
  
  Returns a user map with generated ID.
  Note: ID generation should be injected for testability,
  but shown here for simplicity.
  """
  def create_user(email, password_hash) do
    %{
      id: generate_id(),
      email: email,
      password_hash: password_hash,
      created_at: DateTime.utc_now()
    }
  end

  defp generate_id, do: UUID.uuid4()
end
```

### Test It (Ultra Fast)

```elixir
defmodule MyApp.Domain.UserTest do
  use ExUnit.Case

  test "validates valid email" do
    assert :ok = Domain.User.validate_email("alice@example.com")
  end

  test "rejects invalid email" do
    assert {:error, :invalid_email} = Domain.User.validate_email("not-an-email")
  end

  test "validates strong password" do
    assert :ok = Domain.User.validate_password("securepass123")
  end

  test "rejects weak password" do
    assert {:error, :weak_password} = Domain.User.validate_password("short")
  end
end

# Run it: mix test --only domain
# Speed: <100ms
# Setup: None
# Mocks: None
```

### Key Rules for Domain

❌ **Never do:**
- Import database libraries (Ecto, ActiveRecord, etc.)
- Make HTTP calls
- Read/write files
- Access current time directly (inject it)
- Generate random numbers directly (inject them)
- Call functions from other layers
- Accept dependency-injected services

✅ **Always do:**
- Accept all inputs as parameters
- Return all outputs as return values
- Document what the function does (not how)
- Keep functions small and focused
- Use types/specs to document inputs and outputs

---

## Pattern 2: Service Layer Orchestration

### What It Is

Functions or classes that:
- Take a request (HTTP params, CLI args, job data)
- Call domain logic with appropriate inputs
- Call infrastructure to get/store data
- Handle domain errors and translate them
- Call other services (logging, mailing, etc.)
- Return a response

### Why It Matters

- **Single Responsibility**: Each service does one thing
- **Reusable Domain**: Same domain logic from HTTP, CLI, jobs
- **Error Translation**: Validation errors become HTTP 400, domain errors become 422
- **Orchestration**: Complex operations are explicit and readable
- **Testable**: Can test with mocked infrastructure

### Pattern Structure

```
services/
├── create_user.ex           # Service to create user
├── authenticate_user.ex     # Service to authenticate
├── process_payment.ex       # Service to process payment
└── ...
```

### Example: Create User Service (Elixir)

```elixir
defmodule MyApp.Services.CreateUser do
  @moduledoc """
  Service to create a new user.
  
  Handles:
  - Parameter validation
  - Domain logic
  - Database storage
  - Email notification
  - Error handling
  """

  alias MyApp.Domain.User
  alias MyApp.Adapters

  @doc """
  Create a new user.
  
  Parameters:
  - email (string, required)
  - password (string, required)
  - user_repo (module, injected) - implements DataSource.User behavior
  - mail_service (module, injected) - implements Mailing.Service behavior
  
  Returns:
  - {:ok, user} - User created and email sent
  - {:error, :invalid_email} - Email format invalid
  - {:error, :weak_password} - Password too short
  - {:error, :email_taken} - Email already exists
  - {:error, :mailing_failed} - Email sending failed
  """
  def execute(email, password, user_repo \\ Adapters.UserRepository, mail_service \\ Adapters.MailingService) do
    with :ok <- User.validate_email(email),
         :ok <- User.validate_password(password),
         {:ok, existing_user} <- user_repo.get_by_email(email),
         {:error, _} <- check_user_not_exists(existing_user),
         password_hash = hash_password(password),
         user = User.create_user(email, password_hash),
         {:ok, stored_user} <- user_repo.create(user),
         {:ok, _} <- mail_service.send_verification(stored_user.email) do
      {:ok, stored_user}
    else
      {:error, reason} -> {:error, reason}
      _ -> {:error, :email_taken}
    end
  end

  defp check_user_not_exists(nil), do: {:ok, nil}
  defp check_user_not_exists(_user), do: {:error, :email_taken}

  defp hash_password(password) do
    # Use proper password hashing library in production
    :crypto.hash(:sha256, password) |> Base.encode16()
  end
end
```

### Test It (Fast, with Mocks)

```elixir
defmodule MyApp.Services.CreateUserTest do
  use ExUnit.Case

  test "creates user with valid inputs" do
    user_repo = MockUserRepository.new()
      |> MockUserRepository.expect(:get_by_email, {:error, :not_found})
      |> MockUserRepository.expect(:create, {:ok, %{id: 1, email: "alice@example.com"}})
    
    mail_service = MockMailService.new()
      |> MockMailService.expect(:send_verification, {:ok, nil})

    {:ok, user} = Services.CreateUser.execute(
      "alice@example.com",
      "password123",
      user_repo,
      mail_service
    )

    assert user.id == 1
    assert user.email == "alice@example.com"
  end

  test "rejects invalid email" do
    user_repo = MockUserRepository.new()
    mail_service = MockMailService.new()

    {:error, :invalid_email} = Services.CreateUser.execute(
      "not-an-email",
      "password123",
      user_repo,
      mail_service
    )
  end

  test "rejects weak password" do
    user_repo = MockUserRepository.new()
    mail_service = MockMailService.new()

    {:error, :weak_password} = Services.CreateUser.execute(
      "alice@example.com",
      "short",
      user_repo,
      mail_service
    )
  end

  test "rejects email that already exists" do
    user_repo = MockUserRepository.new()
      |> MockUserRepository.expect(:get_by_email, {:ok, %{id: 1, email: "alice@example.com"}})
    
    mail_service = MockMailService.new()

    {:error, :email_taken} = Services.CreateUser.execute(
      "alice@example.com",
      "password123",
      user_repo,
      mail_service
    )
  end
end

# Speed: <10ms per test
# Setup: Simple mock setup
# Mocks: All external dependencies
```

### Key Rules for Services

❌ **Never do:**
- Business logic directly in the service (move to domain)
- Call infrastructure directly without abstraction
- Mix multiple concerns in one service

✅ **Always do:**
- Call domain logic for validation and calculation
- Dependency inject repositories and services
- Handle errors from domain and infrastructure
- Translate errors to appropriate types
- Document what the service does
- Keep services focused on one operation

---

## Pattern 3: Repository (Data Access)

### What It Is

Classes or modules that:
- Encapsulate database access
- Provide a clean interface to the database
- Translate database records to domain objects
- Handle queries, insertions, updates, deletions
- Are easily mockable for testing

### Why It Matters

- **Testable Domain**: Domain and services don't depend on database
- **Swappable**: Can swap PostgreSQL for MySQL without changing domain
- **Consistent Interface**: All database access goes through repositories
- **Encapsulation**: Database details are hidden

### Pattern Structure

```
adapters/
├── user_repository.ex         # Repository for users
├── order_repository.ex        # Repository for orders
└── ...
```

### Example: User Repository (Elixir)

```elixir
defmodule MyApp.Adapters.UserRepository do
  @moduledoc """
  PostgreSQL implementation of user data access.
  
  Implements the Ports.UserRepository behavior.
  """

  @behaviour MyApp.Ports.UserRepository

  alias MyApp.Repo
  alias MyApp.Database.User

  @doc """
  Get user by email.
  
  Returns:
  - {:ok, user} if found
  - {:error, :not_found} if not found
  """
  @impl true
  def get_by_email(email) do
    case Repo.get_by(User, email: email) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  @doc """
  Create a new user.
  
  Input: user map with email, password_hash
  Returns: {:ok, created_user} or {:error, changeset}
  """
  @impl true
  def create(user_data) do
    %User{}
    |> User.changeset(user_data)
    |> Repo.insert()
  end

  @doc """
  Get user by ID.
  """
  @impl true
  def get(id) do
    case Repo.get(User, id) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  @doc """
  Update user.
  """
  @impl true
  def update(user, updates) do
    user
    |> User.changeset(updates)
    |> Repo.update()
  end

  @doc """
  Delete user.
  """
  @impl true
  def delete(user) do
    Repo.delete(user)
  end
end
```

### Test It (Integration Test)

```elixir
defmodule MyApp.Adapters.UserRepositoryTest do
  use MyApp.DataCase  # Provides database transaction rollback

  test "create user" do
    {:ok, user} = Adapters.UserRepository.create(%{
      email: "alice@example.com",
      password_hash: "hashedpass"
    })

    assert user.email == "alice@example.com"
  end

  test "get user by email" do
    # Setup: create user
    {:ok, created} = Adapters.UserRepository.create(%{
      email: "alice@example.com",
      password_hash: "hashedpass"
    })

    # Test: retrieve by email
    {:ok, retrieved} = Adapters.UserRepository.get_by_email("alice@example.com")

    assert retrieved.id == created.id
  end

  test "get nonexistent user returns error" do
    {:error, :not_found} = Adapters.UserRepository.get_by_email("notfound@example.com")
  end
end

# Speed: <100ms per test (database is involved)
# Setup: Database transaction rollback
# Mocks: None (real database)
```

### Key Rules for Repositories

❌ **Never do:**
- Business logic in the repository
- Call services or domain
- Return database-specific objects to callers
- Mix multiple aggregate roots in one repository

✅ **Always do:**
- Implement the port/behavior interface
- Handle database errors gracefully
- Translate database results to consistent format
- Document what each method does
- Keep queries simple (complex logic goes to domain)

---

## Pattern 4: Ports (Interfaces)

### What It Is

Interfaces or behaviors that:
- Define what a component should do
- Are language-agnostic (not implementation-specific)
- Allow multiple implementations
- Enable testing with mocks
- Make dependencies explicit

### Why It Matters

- **Testable**: Easy to create mock implementations
- **Flexible**: Can swap implementations without changing callers
- **Contract**: Explicit about what's needed
- **Language-Specific**: Each language has its idiom for this

### Pattern Structure

```
ports/
├── user_repository.ex         # UserRepository interface
├── mailing_service.ex         # MailingService interface
└── data_source.ex             # Generic data source interface
```

### Example: Ports (Elixir)

```elixir
defmodule MyApp.Ports.UserRepository do
  @moduledoc """
  Port/Behavior for user data access.
  
  Any module implementing this behavior can be used wherever
  a UserRepository is needed. This allows swapping PostgreSQL
  for MySQL, or using a mock for testing.
  """

  @type user :: %{
    id: integer,
    email: String.t(),
    password_hash: String.t(),
    created_at: DateTime.t()
  }

  @type error :: :not_found | :already_exists | {:validation, term}

  @callback get_by_email(email :: String.t()) :: 
    {:ok, user} | {:error, error}

  @callback get(id :: integer) :: 
    {:ok, user} | {:error, error}

  @callback create(user_data :: map) :: 
    {:ok, user} | {:error, error}

  @callback update(user :: user, updates :: map) :: 
    {:ok, user} | {:error, error}

  @callback delete(user :: user) :: 
    :ok | {:error, error}
end
```

### Example: Mock Implementation

```elixir
defmodule MyApp.Mocks.UserRepository do
  @behaviour MyApp.Ports.UserRepository

  @doc """
  Mock implementation for testing.
  Stores users in memory (process state).
  """

  def new, do: :ets.new(:users, [:set, :public])

  def get_by_email(email) when is_binary(email) do
    case find_by_email(email) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  def get(id) do
    case find_by_id(id) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  def create(user_data) do
    user = Map.merge(user_data, %{
      id: generate_id(),
      created_at: DateTime.utc_now()
    })
    {:ok, user}
  end

  def update(user, updates) do
    {:ok, Map.merge(user, updates)}
  end

  def delete(_user) do
    :ok
  end

  # Private helpers
  defp find_by_email(email), do: nil
  defp find_by_id(id), do: nil
  defp generate_id, do: System.unique_integer([:positive])
end
```

### Key Rules for Ports

❌ **Never do:**
- Implementation-specific details in the port
- Return language-specific objects (use maps/structs)
- Include more methods than are actually used
- Make assumptions about performance

✅ **Always do:**
- Define the contract clearly with types
- Document what each callback does
- Keep the interface minimal
- Allow multiple implementations
- Test that implementations follow the contract

---

## Putting It All Together

### From HTTP Request to Database

```
1. HTTP POST /users
   ↓
2. HTTP Handler (Controller)
   - Parse JSON
   - Extract email, password
   - Call service
   ↓
3. Service (CreateUser)
   - Validate email, password (call domain)
   - Check if user exists (call repo)
   - Create user (call domain)
   - Store user (call repo)
   - Send email (call mail service)
   - Return result
   ↓
4. Domain (User)
   - Validate email format (pure function)
   - Validate password strength (pure function)
   - Create user record (pure function)
   ↓
5. Repository (UserRepository)
   - Insert user record into database
   - Return stored user
   ↓
6. Response sent to client
```

### Testing Strategy

```
Domain Tests (100ms total)
├─ Validate email format ✓
├─ Validate password ✓
└─ Create user record ✓

Service Tests (10s total)
├─ Create user with valid input ✓
├─ Reject invalid email ✓
├─ Reject weak password ✓
└─ Handle email already taken ✓

Repository Tests (100s total)
├─ Create user in database ✓
├─ Retrieve user by email ✓
└─ Handle duplicate email ✓

Integration Tests (minutes total)
├─ Full HTTP flow ✓
└─ API returns correct JSON ✓
```

### Dependency Injection

```elixir
# Production: Real implementations
Services.CreateUser.execute(
  email,
  password,
  Adapters.UserRepository,          # Real PostgreSQL
  Adapters.MailingService            # Real email service
)

# Testing: Mock implementations
Services.CreateUser.execute(
  email,
  password,
  Mocks.UserRepository.new(),        # In-memory
  Mocks.MailingService.new()         # No-op
)
```

---

## Summary

| Layer | Responsibility | Testable | Mocks |
|-------|----------------|----------|-------|
| Domain | Business logic | Yes (no mocks) | None |
| Service | Orchestration | Yes (with mocks) | Repos, services |
| Repository | Data access | Integration test | Real DB |
| Port | Interface | Test implementation | Yes (mock impl) |

When each layer has one job:
- Code is easier to understand
- Tests are faster and more focused
- Changes are isolated
- Reuse is natural

See the language-specific guides in `4-LANGUAGE-SPECIFIC/` for how these patterns look in your language.
