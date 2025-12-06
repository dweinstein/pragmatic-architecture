# Elixir Pragmatic Architecture Patterns

## Overview

This guide covers language-specific patterns for implementing the Pragmatic Architecture framework in Elixir, with a focus on Phoenix web applications. Elixir's functional paradigm, pattern matching, and OTP primitives make it uniquely suited to clean architecture.

## Core Language Features

### Pattern Matching for Domain Logic

Elixir's pattern matching is the foundation of readable domain logic:

```elixir
defmodule MyApp.User.Commands do
  def validate_registration(%{email: email, password: password}) do
    with :ok <- validate_email(email),
         :ok <- validate_password(password) do
      {:ok, :valid}
    else
      {:error, reason} -> {:error, reason}
    end
  end

  defp validate_email(email) do
    if String.contains?(email, "@") do
      :ok
    else
      {:error, "invalid_email"}
    end
  end

  defp validate_password(password) do
    if String.length(password) >= 8 do
      :ok
    else
      {:error, "password_too_short"}
    end
  end
end
```

### Using `with` for Error Handling

The `with` construct is ideal for sequencing operations where any step can fail:

```elixir
def create_order(user_id, items) do
  with {:ok, user} <- UserRepo.get(user_id),
       {:ok, validated_items} <- validate_items(items),
       {:ok, order} <- OrderService.create(user, validated_items) do
    {:ok, order}
  else
    {:error, :not_found} -> {:error, "User not found"}
    {:error, :invalid_items} -> {:error, "Invalid items"}
    error -> error
  end
end
```

## Pattern Structure

### Domain Module

Domain modules contain pure business logic with no side effects:

```elixir
defmodule MyApp.Order do
  @moduledoc """
  Order domain logic
  """
  
  defstruct [:id, :user_id, :items, :total, :status]

  @type t :: %__MODULE__{
    id: String.t(),
    user_id: String.t(),
    items: list(map()),
    total: float(),
    status: atom()
  }

  # Pure functions - no I/O
  def calculate_total(items) do
    Enum.reduce(items, 0, &(&1.price * &1.quantity + &2))
  end

  def apply_discount(%__MODULE__{total: total}, percent) when percent > 0 do
    {:ok, total * (1 - percent / 100)}
  end

  def apply_discount(_, _), do: {:error, "invalid_discount"}

  def is_eligible_for_free_shipping?(total), do: total > 100
end
```

### Service Layer

Services orchestrate domain logic and manage dependencies:

```elixir
defmodule MyApp.OrderService do
  @moduledoc """
  Order business operations using domain logic and repositories
  """
  
  alias MyApp.{Order, OrderRepo, UserRepo, PaymentAdapter}

  def create_order(user_id, items, opts \\ []) do
    repo = Keyword.get(opts, :repo, OrderRepo)
    payment = Keyword.get(opts, :payment, PaymentAdapter)
    
    with {:ok, user} <- UserRepo.get(user_id),
         {:ok, validated_items} <- validate_items(items),
         total = Order.calculate_total(validated_items),
         {:ok, order} <- repo.insert(%Order{
           user_id: user_id,
           items: validated_items,
           total: total,
           status: :pending
         }),
         {:ok, _charge} <- payment.charge(user.payment_method, total) do
      {:ok, order}
    else
      {:error, :user_not_found} -> {:error, "User not found"}
      {:error, :payment_declined} -> {:error, "Payment declined"}
      error -> error
    end
  end

  def apply_discount_code(order_id, code) do
    with {:ok, order} <- OrderRepo.get(order_id),
         {:ok, discount} <- DiscountService.validate_code(code),
         {:ok, new_total} <- Order.apply_discount(order, discount.percent),
         updated_order = %Order{order | total: new_total},
         {:ok, saved} <- OrderRepo.update(updated_order) do
      {:ok, saved}
    else
      error -> error
    end
  end

  defp validate_items(items) do
    if Enum.empty?(items) do
      {:error, "no_items"}
    else
      {:ok, items}
    end
  end
end
```

### Repository Pattern

Repositories abstract data access and return domain structs:

```elixir
defmodule MyApp.OrderRepo do
  @moduledoc """
  Order repository - implements the OrderPort interface
  """
  
  alias MyApp.Order
  require Ecto.Query

  @behaviour MyApp.Ports.OrderPort

  def get(id) do
    case MyApp.Repo.get(MyApp.Schemas.Order, id) do
      nil -> {:error, :not_found}
      schema -> {:ok, schema_to_domain(schema)}
    end
  end

  def insert(%Order{} = order) do
    schema = domain_to_schema(order)
    
    case MyApp.Repo.insert(schema) do
      {:ok, saved_schema} -> {:ok, schema_to_domain(saved_schema)}
      {:error, _} -> {:error, :insert_failed}
    end
  end

  def update(%Order{} = order) do
    schema = domain_to_schema(order)
    
    case MyApp.Repo.update(schema) do
      {:ok, saved_schema} -> {:ok, schema_to_domain(saved_schema)}
      {:error, _} -> {:error, :update_failed}
    end
  end

  def list_by_user(user_id) do
    MyApp.Repo.all(
      from(o in MyApp.Schemas.Order, where: o.user_id == ^user_id)
    )
    |> Enum.map(&schema_to_domain/1)
  end

  # Domain <-> Schema mapping
  defp schema_to_domain(schema) do
    %Order{
      id: schema.id,
      user_id: schema.user_id,
      items: schema.items,
      total: schema.total,
      status: String.to_atom(schema.status)
    }
  end

  defp domain_to_schema(%Order{} = order) do
    %MyApp.Schemas.Order{
      id: order.id,
      user_id: order.user_id,
      items: order.items,
      total: order.total,
      status: Atom.to_string(order.status)
    }
  end
end
```

### Port Interface

Ports define contracts for adapters:

```elixir
defmodule MyApp.Ports.OrderPort do
  @moduledoc """
  Port (interface) for order repository
  """
  
  alias MyApp.Order

  @type result(t) :: {:ok, t} | {:error, atom()}

  @callback get(id :: String.t()) :: result(Order.t())
  @callback insert(order :: Order.t()) :: result(Order.t())
  @callback update(order :: Order.t()) :: result(Order.t())
  @callback list_by_user(user_id :: String.t()) :: list(Order.t())
end
```

### Adapter Pattern

Adapters implement ports for external services:

```elixir
defmodule MyApp.Adapters.StripePayment do
  @moduledoc """
  Stripe payment adapter
  """
  
  @behaviour MyApp.Ports.PaymentPort

  def charge(payment_method_id, amount) do
    case Stripe.charge(payment_method_id, amount) do
      {:ok, charge} -> {:ok, %{id: charge.id, amount: charge.amount}}
      {:error, reason} -> {:error, reason}
    end
  end

  def refund(charge_id, amount) do
    case Stripe.refund(charge_id, amount) do
      {:ok, refund} -> {:ok, %{id: refund.id, amount: refund.amount}}
      {:error, reason} -> {:error, reason}
    end
  end
end

defmodule MyApp.Adapters.MockPayment do
  @moduledoc """
  Mock payment adapter for testing
  """
  
  @behaviour MyApp.Ports.PaymentPort

  def charge(_payment_method_id, amount) do
    {:ok, %{id: "mock-#{System.unique_integer()}", amount: amount}}
  end

  def refund(charge_id, amount) do
    {:ok, %{id: "mock-refund-#{charge_id}", amount: amount}}
  end
end
```

## Testing Strategy

### Unit Tests (Domain)

Test pure domain logic with no setup:

```elixir
defmodule MyApp.OrderTest do
  use ExUnit.Case

  describe "calculate_total/1" do
    test "sums item prices with quantities" do
      items = [
        %{price: 10.0, quantity: 2},
        %{price: 5.0, quantity: 1}
      ]
      
      assert MyApp.Order.calculate_total(items) == 25.0
    end
  end

  describe "apply_discount/2" do
    test "applies percentage discount" do
      order = %MyApp.Order{total: 100.0}
      {:ok, result} = MyApp.Order.apply_discount(order, 10)
      assert result == 90.0
    end

    test "rejects invalid discount" do
      order = %MyApp.Order{total: 100.0}
      {:error, _} = MyApp.Order.apply_discount(order, -10)
    end
  end
end
```

### Integration Tests (Service)

Mock dependencies and test orchestration:

```elixir
defmodule MyApp.OrderServiceTest do
  use ExUnit.Case

  describe "create_order/2" do
    test "creates order with valid user and items" do
      user = %{id: "user-1", payment_method: "pm_test"}
      items = [%{price: 10.0, quantity: 1}]

      result =
        MyApp.OrderService.create_order(user.id, items, [
          repo: MockOrderRepo,
          payment: MockPaymentAdapter
        ])

      assert {:ok, order} = result
      assert order.total == 10.0
      assert order.status == :pending
    end

    test "returns error when user not found" do
      result =
        MyApp.OrderService.create_order("nonexistent", [], [
          repo: MockOrderRepo
        ])

      assert {:error, _} = result
    end
  end
end

defmodule MockOrderRepo do
  def insert(%MyApp.Order{} = order) do
    {:ok, %MyApp.Order{order | id: "order-1"}}
  end

  def get("nonexistent"), do: {:error, :not_found}
end
```

## Dependency Injection

Elixir uses function parameters for dependency injection:

```elixir
defmodule MyApp.OrderService do
  # Dependencies passed as options
  def create_order(user_id, items, opts \\ []) do
    repo = Keyword.get(opts, :repo, OrderRepo)
    payment = Keyword.get(opts, :payment, PaymentAdapter)
    
    # Use injected dependencies
    with {:ok, order} <- repo.insert(order),
         {:ok, _} <- payment.charge(...) do
      {:ok, order}
    end
  end
end

# In production
OrderService.create_order(user_id, items)

# In tests
OrderService.create_order(user_id, items,
  repo: MockOrderRepo,
  payment: MockPaymentAdapter
)
```

Or use application configuration:

```elixir
# config/config.exs
config :my_app,
  order_repo: MyApp.OrderRepo,
  payment_adapter: MyApp.Adapters.StripePayment

# In service
defmodule MyApp.OrderService do
  @repo Application.compile_env!(:my_app, :order_repo)
  @payment Application.compile_env!(:my_app, :payment_adapter)
end
```

## Error Handling

### Domain-Level Errors

Domain modules define error types:

```elixir
defmodule MyApp.Order do
  @type create_error :: :invalid_email | :password_too_short | :duplicate_user

  def validate(%{email: email} = user) do
    cond do
      not valid_email?(email) -> {:error, :invalid_email}
      true -> {:ok, user}
    end
  end
end
```

### Service-Level Errors

Services translate domain and infrastructure errors:

```elixir
defmodule MyApp.OrderService do
  def create_order(user_id, items) do
    with {:ok, user} <- UserRepo.get(user_id),
         {:ok, order} <- build_order(user, items) do
      {:ok, order}
    else
      {:error, :not_found} -> {:error, :user_not_found}
      {:error, :db_error} -> {:error, :internal_error}
      error -> error
    end
  end
end
```

### HTTP-Level Responses (LiveView/Controller)

Controllers translate service results to HTTP responses:

```elixir
defmodule MyAppWeb.OrderController do
  def create(conn, params) do
    case OrderService.create_order(params["user_id"], params["items"]) do
      {:ok, order} ->
        json(conn, %{status: "ok", order: order})

      {:error, :user_not_found} ->
        conn |> put_status(404) |> json(%{error: "User not found"})

      {:error, :invalid_items} ->
        conn |> put_status(400) |> json(%{error: "Invalid items"})

      {:error, _} ->
        conn |> put_status(500) |> json(%{error: "Internal server error"})
    end
  end
end
```

## Phoenix LiveView Integration

### Organizing LiveView Code

Keep LiveView lean by delegating to services:

```elixir
defmodule MyAppWeb.OrderLive.Create do
  use MyAppWeb, :live_view

  def mount(_params, _session, socket) do
    {:ok, assign(socket, form: to_form(%{}))}
  end

  def handle_event("submit", %{"order" => params}, socket) do
    case OrderService.create_order(socket.assigns.current_user.id, params["items"]) do
      {:ok, order} ->
        {:noreply,
         socket
         |> put_flash(:info, "Order created")
         |> push_navigate(to: ~p"/orders/#{order.id}")}

      {:error, reason} ->
        {:noreply, put_flash(socket, :error, error_message(reason))}
    end
  end

  defp error_message(:user_not_found), do: "User not found"
  defp error_message(:invalid_items), do: "Invalid items"
  defp error_message(_), do: "An error occurred"
end
```

## Elixir-Specific Advantages

1. **Pattern Matching**: Makes domain logic naturally expressive
2. **Pipe Operator**: Sequences operations clearly
3. **Guard Clauses**: Enforces invariants at function level
4. **Immutability**: Eliminates entire classes of bugs
5. **Supervisor Trees**: Built-in process management
6. **Ecto**: Mature ORM with great patterns for repositories
7. **Behaviours**: Enforces interface contracts at compile time

## Common Pitfalls

### ❌ Putting I/O in Domain Logic

```elixir
# BAD
def calculate_total(items) do
  Logger.info("Calculating total")  # ← I/O in domain
  Enum.sum(items)
end

# GOOD
def calculate_total(items) do
  Enum.sum(items)
end
# Logging happens in service or controller
```

### ❌ Returning Ecto Schemas from Services

```elixir
# BAD
def get_user(id) do
  Repo.get(User, id)  # ← Returns Ecto schema
end

# GOOD
def get_user(id) do
  case Repo.get(User, id) do
    nil -> {:error, :not_found}
    schema -> {:ok, to_domain(schema)}
  end
end
```

### ❌ Tight Coupling to Repo

```elixir
# BAD
def create_order(user_id, items) do
  MyApp.Repo.insert(...)  # ← Hard dependency
end

# GOOD
def create_order(user_id, items, opts \\ []) do
  repo = Keyword.get(opts, :repo, MyApp.Repo)
  repo.insert(...)
end
```

## See Also

- [Service Layer Guide](../../3-IMPLEMENT/SERVICE_LAYER_GUIDE.md)
- [Repository Pattern](../../3-IMPLEMENT/REPOSITORY_PATTERN.md)
- [Ports & Adapters](../../3-IMPLEMENT/PORTS_ADAPTERS_GUIDE.md)
- [Examples](./examples/)
