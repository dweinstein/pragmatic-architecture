# Repository Pattern Implementation Guide

How to build repositories that abstract database access and enable testing.

## What is a Repository?

A repository is a class/module that:
- Encapsulates all database access for one entity/aggregate
- Provides a clean, testable interface
- Translates database records to domain objects
- Handles queries, inserts, updates, deletes
- Implements a port/interface for testability

**Repository ≠ Domain**: Repositories talk to the database. Domain doesn't know they exist.

---

## Why Use Repositories?

### Without Repositories

```elixir
# Business logic mixes with database code
def create_user(email, password_hash) do
  user = %User{email: email, password_hash: password_hash}
  case Repo.insert(user) do
    {:ok, user} -> {:ok, user}
    {:error, changeset} -> {:error, changeset}
  end
end

# Problems:
# - Can't test without database
# - Bound to Ecto/Postgres
# - Hard to swap databases
# - Database errors bubble up everywhere
```

### With Repositories

```elixir
# Domain doesn't care about database
def create_user(email, password_hash, user_repo) do
  user_repo.create(%{email: email, password_hash: password_hash})
end

# Benefits:
# - Test with mock repository
# - Can swap databases
# - Clean separation of concerns
# - Easy to change database
```

---

## Repository Structure

### File Organization

```
adapters/
├── postgres/
│   ├── user_repository.ex      # PostgreSQL user repository
│   └── order_repository.ex     # PostgreSQL order repository
└── mysql/                       # Could add MySQL later
    └── user_repository.ex
```

Or simpler (if single database):

```
adapters/
├── user_repository.ex
├── order_repository.ex
└── order_item_repository.ex
```

---

## Repository Anatomy

### Part 1: Port Definition

Define the interface first (what the repository must do):

```elixir
defmodule MyApp.Ports.UserRepository do
  @moduledoc """
  Interface for user data access.
  
  Implementations include:
  - PostgreSQL (Adapters.UserRepository)
  - Mock (Mocks.UserRepository)
  - MySQL (future)
  """

  @type user :: %{
    id: integer,
    email: String.t(),
    password_hash: String.t(),
    created_at: DateTime.t()
  }

  @type error :: :not_found | :already_exists | {:validation, String.t()}

  # All database operations the repository supports
  @callback create(data :: map) :: {:ok, user} | {:error, error}
  @callback get(id :: integer) :: {:ok, user} | {:error, error}
  @callback get_by_email(email :: String.t()) :: {:ok, user} | {:error, error}
  @callback update(user :: user, updates :: map) :: {:ok, user} | {:error, error}
  @callback delete(user :: user) :: :ok | {:error, error}
  @callback list(opts :: Keyword.t()) :: {:ok, [user]} | {:error, error}
end
```

### Part 2: Implementation

```elixir
defmodule MyApp.Adapters.UserRepository do
  @behaviour MyApp.Ports.UserRepository

  alias MyApp.Repo
  alias MyApp.Database.User

  @doc """
  Create a new user record in the database.
  
  Parameters:
  - data: Map with email, password_hash
  
  Returns:
  - {:ok, user} - User created
  - {:error, :already_exists} - Email already exists
  - {:error, reason} - Other database error
  """
  @impl true
  def create(data) do
    case Repo.insert(%User{} |> User.changeset(data)) do
      {:ok, user} -> {:ok, format_user(user)}
      {:error, %{errors: [email: {_msg, [unique: true]}]}} -> {:error, :already_exists}
      {:error, changeset} -> {:error, format_error(changeset)}
    end
  end

  @doc """
  Get user by ID.
  
  Returns:
  - {:ok, user} - User found
  - {:error, :not_found} - User doesn't exist
  """
  @impl true
  def get(id) when is_integer(id) do
    case Repo.get(User, id) do
      nil -> {:error, :not_found}
      user -> {:ok, format_user(user)}
    end
  end

  @doc """
  Get user by email.
  """
  @impl true
  def get_by_email(email) when is_binary(email) do
    case Repo.get_by(User, email: email) do
      nil -> {:error, :not_found}
      user -> {:ok, format_user(user)}
    end
  end

  @doc """
  Update a user.
  """
  @impl true
  def update(user, updates) do
    user
    |> User.changeset(updates)
    |> Repo.update()
    |> case do
      {:ok, updated} -> {:ok, format_user(updated)}
      {:error, changeset} -> {:error, format_error(changeset)}
    end
  end

  @doc """
  Delete a user.
  """
  @impl true
  def delete(user) do
    Repo.delete(user)
    |> case do
      {:ok, _} -> :ok
      {:error, reason} -> {:error, reason}
    end
  end

  @doc """
  List users with pagination.
  
  Options:
  - limit: Number of records (default: 20)
  - offset: Offset for pagination (default: 0)
  - order_by: Field to order by (default: :inserted_at)
  """
  @impl true
  def list(opts \\ []) do
    limit = Keyword.get(opts, :limit, 20)
    offset = Keyword.get(opts, :offset, 0)
    order_by = Keyword.get(opts, :order_by, :inserted_at)

    users = User
      |> User.sort_by(order_by)
      |> Repo.paginate(limit: limit, offset: offset)
      |> Enum.map(&format_user/1)

    {:ok, users}
  end

  # Private Helpers

  defp format_user(user) do
    %{
      id: user.id,
      email: user.email,
      password_hash: user.password_hash,
      created_at: user.inserted_at
    }
  end

  defp format_error(changeset) do
    errors = Ecto.Changeset.traverse_errors(changeset, fn {msg, _} -> msg end)
    {:validation, inspect(errors)}
  end
end
```

---

## Query Patterns

### Pattern: Simple Get

```elixir
@impl true
def get(id) do
  case Repo.get(User, id) do
    nil -> {:error, :not_found}
    user -> {:ok, format_user(user)}
  end
end
```

### Pattern: Get with Associations

When you need related data:

```elixir
@impl true
def get_with_orders(user_id) do
  case Repo.get(User, user_id) |> Repo.preload(:orders) do
    nil -> {:error, :not_found}
    user -> {:ok, format_user(user)}
  end
end
```

### Pattern: Search/Filter

```elixir
@impl true
def find_by_email_domain(domain) do
  users = from(u in User,
    where: like(u.email, ^"%@#{domain}")
  )
  |> Repo.all()
  |> Enum.map(&format_user/1)

  {:ok, users}
end
```

### Pattern: Exists Check

```elixir
@impl true
def exists?(email) do
  exists = from(u in User, where: u.email == ^email) |> Repo.exists?()
  {:ok, exists}
end
```

### Pattern: Count

```elixir
@impl true
def count() do
  count = Repo.aggregate(User, :count, :id)
  {:ok, count}
end
```

---

## Error Handling

### Consistent Error Types

Return the same error types as defined in the port:

```elixir
# From port
@type error :: :not_found | :already_exists | {:validation, String.t()}

# In implementation
def create(data) do
  case Repo.insert(%User{} |> User.changeset(data)) do
    {:ok, user} -> {:ok, user}
    {:error, %{errors: [email: {_, [unique: true]}]}} -> 
      {:error, :already_exists}
    {:error, changeset} -> 
      {:error, {:validation, format_errors(changeset)}}
  end
end
```

### Translating Database Errors

```elixir
def delete(user) do
  case Repo.delete(user) do
    {:ok, _} -> :ok
    {:error, %Postgrex.Error{code: :foreign_key_violation}} ->
      {:error, :has_dependent_records}
    {:error, _} ->
      {:error, :database_error}
  end
end
```

---

## Transactions

When you need multiple repositories in a transaction:

```elixir
def create_with_payment(user_data, payment_data, user_repo, payment_repo) do
  Repo.transaction(fn ->
    with {:ok, user} <- user_repo.create(user_data),
         {:ok, payment} <- payment_repo.create(payment_data |> Map.put(:user_id, user.id)) do
      {:ok, {user, payment}}
    else
      {:error, reason} -> Repo.rollback(reason)
    end
  end)
end
```

---

## Batch Operations

For efficient bulk operations:

```elixir
def create_many(data_list) do
  data_list
  |> Enum.map(&User.changeset(%User{}, &1))
  |> Enum.with_index()
  |> Enum.reduce([], fn {changeset, idx}, acc ->
    case Repo.insert(changeset) do
      {:ok, user} -> [format_user(user) | acc]
      {:error, reason} -> raise "Failed at index #{idx}: #{inspect(reason)}"
    end
  end)
  |> Enum.reverse()
end
```

Or more efficiently with raw SQL:

```elixir
def delete_many(ids) do
  from(u in User, where: u.id in ^ids)
  |> Repo.delete_all()
end
```

---

## Testing Repositories

### Integration Test (with Real Database)

```elixir
defmodule MyApp.Adapters.UserRepositoryTest do
  use MyApp.DataCase  # Sets up database transaction rollback

  alias MyApp.Adapters.UserRepository

  describe "create" do
    test "creates a user with valid data" do
      {:ok, user} = UserRepository.create(%{
        email: "alice@example.com",
        password_hash: "hashedpass"
      })

      assert user.id is not nil
      assert user.email == "alice@example.com"
    end

    test "returns error if email already exists" do
      UserRepository.create(%{email: "alice@example.com", password_hash: "hash1"})

      {:error, :already_exists} = UserRepository.create(%{
        email: "alice@example.com",
        password_hash: "hash2"
      })
    end
  end

  describe "get" do
    test "retrieves user by id" do
      {:ok, created} = UserRepository.create(%{
        email: "alice@example.com",
        password_hash: "hash"
      })

      {:ok, found} = UserRepository.get(created.id)
      assert found.email == created.email
    end

    test "returns not_found for nonexistent user" do
      {:error, :not_found} = UserRepository.get(999)
    end
  end
end
```

### Mock Repository (for Unit Tests)

```elixir
defmodule MyApp.Mocks.UserRepository do
  @behaviour MyApp.Ports.UserRepository

  def new do
    Agent.start_link(fn -> %{} end)
  end

  def create(repo, data) do
    user = Map.merge(data, %{
      id: generate_id(),
      created_at: DateTime.utc_now()
    })
    Agent.update(repo, &Map.put(&1, user.id, user))
    {:ok, user}
  end

  def get(repo, id) do
    case Agent.get(repo, &Map.get(&1, id)) do
      nil -> {:error, :not_found}
      user -> {:ok, user}
    end
  end

  def get_by_email(repo, email) do
    case Agent.get(repo, fn users ->
      Enum.find(users, fn {_, u} -> u.email == email end)
    end) do
      nil -> {:error, :not_found}
      {_, user} -> {:ok, user}
    end
  end

  def update(repo, user, updates) do
    updated = Map.merge(user, updates)
    Agent.update(repo, &Map.put(&1, user.id, updated))
    {:ok, updated}
  end

  def delete(repo, user) do
    Agent.update(repo, &Map.delete(&1, user.id))
    :ok
  end

  def list(repo, _opts) do
    users = Agent.get(repo, &Map.values/1)
    {:ok, users}
  end

  defp generate_id, do: System.unique_integer([:positive])
end
```

---

## Common Repository Methods

### CRUD Operations

| Method | Purpose | Returns |
|--------|---------|---------|
| `create(data)` | Insert new record | `{:ok, record}` or `{:error, reason}` |
| `get(id)` | Get by ID | `{:ok, record}` or `{:error, :not_found}` |
| `update(record, changes)` | Update record | `{:ok, updated}` or `{:error, reason}` |
| `delete(record)` | Delete record | `:ok` or `{:error, reason}` |

### Query Operations

| Method | Purpose | Returns |
|--------|---------|---------|
| `list(opts)` | List all records | `{:ok, [records]}` |
| `find_by(field, value)` | Find by field | `{:ok, record}` or `{:error, :not_found}` |
| `count()` | Count records | `{:ok, count}` |
| `exists?(id)` | Check if exists | `{:ok, boolean}` |

---

## Anti-Patterns to Avoid

### ❌ Repository Calling Service

```elixir
# WRONG: Repository calling service
def create(data, user_service) do
  user_service.validate(data)
  Repo.insert(...)
end

# RIGHT: Service calls repository
def create(repo, data) do
  Repo.insert(...)
end
```

### ❌ Business Logic in Repository

```elixir
# WRONG: Business logic in repository
def get_premium_users(repo) do
  from(u in User, where: u.subscription == "premium" and u.active == true)
  |> Repo.all()
end

# RIGHT: Plain data access, logic elsewhere
def get_premium_users(repo) do
  from(u in User, where: u.subscription == "premium")
  |> Repo.all()
end

# Domain/Service filters for active
```

### ❌ Exposing Database Models

```elixir
# WRONG: Returning Ecto structs
def get(id) do
  case Repo.get(User, id) do
    nil -> {:error, :not_found}
    user -> {:ok, user}  # Returns Ecto.Schema struct
  end
end

# RIGHT: Return plain maps
def get(id) do
  case Repo.get(User, id) do
    nil -> {:error, :not_found}
    user -> {:ok, format_user(user)}  # Returns map
  end
end
```

---

## Summary

A good repository:
- ✅ Implements a port/interface
- ✅ Hides database details
- ✅ Returns consistent error types
- ✅ Translates database errors appropriately
- ✅ Is easily mockable
- ✅ Handles transactions properly
- ✅ Returns plain maps, not database models
- ✅ Has clear, documented methods

Repositories are the bridge between:
- **Domain**: Pure business logic
- **Database**: Ecto, ActiveRecord, Mongoose, etc.

They let you:
- Test domain without database
- Swap databases without changing domain
- Make database queries as simple or complex as needed
- Keep database details out of business logic
