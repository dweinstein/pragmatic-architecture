# Ports & Adapters (Hexagonal Architecture) Implementation Guide

How to define interfaces (ports) and implementations (adapters) to enable testing and swapping.

---

## Core Concepts

### Port (Interface)

A port defines **what** something should do, not **how** it does it.

```elixir
# Port: The contract
defmodule MyApp.Ports.EmailService do
  @callback send_email(to :: String.t(), subject :: String.t(), body :: String.t()) ::
    :ok | {:error, String.t()}
end
```

### Adapter (Implementation)

An adapter is a specific implementation of a port.

```elixir
# Adapter 1: Using SendGrid
defmodule MyApp.Adapters.SendGridEmailService do
  @behaviour MyApp.Ports.EmailService
  
  def send_email(to, subject, body) do
    # Use SendGrid API
  end
end

# Adapter 2: Using AWS SES
defmodule MyApp.Adapters.AWSEmailService do
  @behaviour MyApp.Ports.EmailService
  
  def send_email(to, subject, body) do
    # Use AWS SES API
  end
end

# Adapter 3: Logging (for testing)
defmodule MyApp.Mocks.LoggingEmailService do
  @behaviour MyApp.Ports.EmailService
  
  def send_email(to, subject, body) do
    Logger.info("Email to #{to}: #{subject}")
    :ok
  end
end
```

---

## Why Ports & Adapters?

### Without Ports & Adapters

```elixir
# Service depends on specific implementation
defmodule Services.SendWelcomeEmail do
  def execute(user) do
    # Tightly coupled to SendGrid
    Adapters.SendGridEmailService.send_email(
      user.email,
      "Welcome!",
      "Thanks for signing up"
    )
  end
end

# Problems:
# - Hard to test (need SendGrid account)
# - Hard to switch email providers
# - Service knows about implementation details
```

### With Ports & Adapters

```elixir
# Service depends on interface
defmodule Services.SendWelcomeEmail do
  def execute(user, email_service) do
    email_service.send_email(
      user.email,
      "Welcome!",
      "Thanks for signing up"
    )
  end
end

# Benefits:
# - Test with mock (no external service)
# - Easy to switch providers
# - Service doesn't know implementation
```

---

## Port Definition

### What Makes a Good Port?

1. **Focused**: One responsibility
2. **Small**: Minimal methods (3-5 typically)
3. **Language-Agnostic**: Types not tied to one language
4. **Clear Contract**: Documented what it does
5. **Stable**: Unlikely to change frequently

### Port Examples

#### Port: Email Service

```elixir
defmodule MyApp.Ports.EmailService do
  @moduledoc """
  Port for sending emails.
  
  Implementations:
  - SendGrid: Adapters.SendGridEmailService
  - AWS SES: Adapters.AWSEmailService
  - Logging: Mocks.LoggingEmailService (testing)
  """

  @type result :: :ok | {:error, String.t()}

  @callback send_email(
    to :: String.t(),
    subject :: String.t(),
    body :: String.t()
  ) :: result

  @callback send_email_with_template(
    to :: String.t(),
    template_id :: String.t(),
    variables :: map
  ) :: result
end
```

#### Port: Data Source (Generic)

```elixir
defmodule MyApp.Ports.DataSource do
  @moduledoc """
  Generic port for data access.
  
  Implementations:
  - PostgreSQL: Adapters.PostgreSQLDataSource
  - MongoDB: Adapters.MongoDBDataSource
  - In-Memory: Mocks.InMemoryDataSource (testing)
  """

  @type query :: any
  @type filter :: map
  @type result :: {:ok, any} | {:error, String.t()}

  @callback query(query_type :: atom, filters :: filter) :: result
  @callback create(entity_type :: atom, data :: map) :: result
  @callback update(entity_type :: atom, id :: any, updates :: map) :: result
  @callback delete(entity_type :: atom, id :: any) :: result
end
```

#### Port: Cache Service

```elixir
defmodule MyApp.Ports.CacheService do
  @moduledoc """
  Port for caching.
  
  Implementations:
  - Redis: Adapters.RedisCache
  - Memory: Adapters.MemoryCache
  - Noop: Mocks.NoopCache (testing)
  """

  @type key :: String.t()
  @type value :: any
  @type ttl :: integer  # seconds
  @type result :: {:ok, value} | {:error, :not_found}

  @callback get(key :: key) :: result
  @callback set(key :: key, value :: value, ttl :: ttl) :: :ok
  @callback delete(key :: key) :: :ok
  @callback clear() :: :ok
end
```

#### Port: HTTP Client

```elixir
defmodule MyApp.Ports.HTTPClient do
  @moduledoc """
  Port for making HTTP requests.
  
  Implementations:
  - HTTPClient/Req: Adapters.HTTPClientAdapter
  - Mock: Mocks.MockHTTPClient
  """

  @type method :: :get | :post | :put | :delete
  @type url :: String.t()
  @type body :: String.t() | binary | nil
  @type headers :: [{String.t(), String.t()}]
  @type result :: {:ok, map} | {:error, String.t()}

  @callback request(
    method :: method,
    url :: url,
    body :: body,
    headers :: headers
  ) :: result
end
```

---

## Adapter Implementation

### Adapter: Real Implementation

```elixir
defmodule MyApp.Adapters.SendGridEmailService do
  @behaviour MyApp.Ports.EmailService

  @moduledoc """
  SendGrid implementation of email service.
  """

  require Logger

  @impl true
  def send_email(to, subject, body) do
    payload = %{
      "personalizations" => [%{
        "to" => [%{"email" => to}]
      }],
      "from" => %{"email" => sendgrid_from()},
      "subject" => subject,
      "content" => [%{"type" => "text/plain", "value" => body}]
    }

    case HTTPClient.post("https://api.sendgrid.com/v3/mail/send", payload) do
      {:ok, _response} ->
        Logger.info("Email sent to #{to}")
        :ok

      {:error, reason} ->
        Logger.error("Failed to send email to #{to}: #{reason}")
        {:error, reason}
    end
  end

  @impl true
  def send_email_with_template(to, template_id, variables) do
    payload = %{
      "personalizations" => [%{
        "to" => [%{"email" => to}],
        "dynamic_template_data" => variables
      }],
      "from" => %{"email" => sendgrid_from()},
      "template_id" => template_id
    }

    case HTTPClient.post("https://api.sendgrid.com/v3/mail/send", payload) do
      {:ok, _response} -> :ok
      {:error, reason} -> {:error, reason}
    end
  end

  defp sendgrid_from do
    Application.get_env(:my_app, :sendgrid_from_email, "noreply@example.com")
  end
end
```

### Adapter: Mock Implementation (for Testing)

```elixir
defmodule MyApp.Mocks.EmailService do
  @behaviour MyApp.Ports.EmailService

  @moduledoc """
  In-memory mock implementation for testing.
  Stores emails sent instead of actually sending.
  """

  @impl true
  def send_email(to, subject, body) do
    email = %{to: to, subject: subject, body: body, timestamp: DateTime.utc_now()}
    Agent.update(:test_emails, &[email | &1])
    :ok
  end

  @impl true
  def send_email_with_template(to, template_id, variables) do
    email = %{
      to: to,
      template_id: template_id,
      variables: variables,
      timestamp: DateTime.utc_now()
    }
    Agent.update(:test_emails, &[email | &1])
    :ok
  end

  # Test helpers
  def reset_emails do
    Agent.update(:test_emails, fn _ -> [] end)
  end

  def get_emails do
    Agent.get(:test_emails, & &1)
  end

  def emails_to(email) do
    :test_emails
    |> Agent.get(& &1)
    |> Enum.filter(&(&1.to == email))
  end
end
```

---

## Wiring Adapters

### Option 1: Dependency Injection

Pass adapter as parameter:

```elixir
defmodule Services.SendWelcomeEmail do
  def execute(user, email_service \\ Adapters.SendGridEmailService) do
    email_service.send_email(
      user.email,
      "Welcome!",
      "Thanks for signing up"
    )
  end
end

# Production
Services.SendWelcomeEmail.execute(user)  # Uses SendGrid

# Test
Services.SendWelcomeEmail.execute(user, Mocks.EmailService)  # Uses mock
```

### Option 2: Configuration-Based

Configure which adapter to use:

```elixir
# config/config.exs
config :my_app, email_service: Adapters.SendGridEmailService

# config/test.exs
config :my_app, email_service: Mocks.EmailService

# In service
defmodule Services.SendWelcomeEmail do
  def execute(user) do
    email_service = Application.get_env(:my_app, :email_service)
    email_service.send_email(user.email, "Welcome!", "Thanks for signing up")
  end
end
```

### Option 3: Strategy Pattern with Modules

```elixir
defmodule MyApp.Adapters do
  def email_service do
    case Application.get_env(:my_app, :email_adapter, :sendgrid) do
      :sendgrid -> Adapters.SendGridEmailService
      :aws -> Adapters.AWSEmailService
      :smtp -> Adapters.SMTPEmailService
    end
  end

  def cache_service do
    case Application.get_env(:my_app, :cache_adapter, :redis) do
      :redis -> Adapters.RedisCache
      :memory -> Adapters.MemoryCache
    end
  end
end

# In service
defmodule Services.SendWelcomeEmail do
  def execute(user) do
    email_service = Adapters.email_service()
    email_service.send_email(user.email, "Welcome!", "Thanks for signing up")
  end
end
```

---

## Common Port & Adapter Pairs

### Pair 1: Email Service

**Port**: `Ports.EmailService`
- `send_email(to, subject, body)`
- `send_email_with_template(to, template_id, vars)`

**Adapters**:
- `Adapters.SendGridEmailService` (real)
- `Adapters.AWSEmailService` (real)
- `Mocks.EmailService` (test)

### Pair 2: Cache Service

**Port**: `Ports.CacheService`
- `get(key)`
- `set(key, value, ttl)`
- `delete(key)`

**Adapters**:
- `Adapters.RedisCache` (real)
- `Adapters.MemoryCache` (real)
- `Mocks.NoopCache` (test)

### Pair 3: HTTP Client

**Port**: `Ports.HTTPClient`
- `request(method, url, body, headers)`
- `get(url)`
- `post(url, body)`

**Adapters**:
- `Adapters.ReqHTTPClient` (real)
- `Adapters.HTTPoisonHTTPClient` (real)
- `Mocks.MockHTTPClient` (test)

### Pair 4: Data Source (Repository)

**Port**: `Ports.UserRepository`
- `get(id)`
- `create(data)`
- `update(user, changes)`
- `delete(user)`

**Adapters**:
- `Adapters.PostgreSQLUserRepository` (real)
- `Adapters.MySQLUserRepository` (real)
- `Mocks.InMemoryUserRepository` (test)

---

## Testing with Ports & Adapters

### Without Mock Adapter

```elixir
# Hard to test
def test_send_welcome_email do
  user = create_user()
  
  # Need SendGrid account, keys, etc.
  Services.SendWelcomeEmail.execute(user)
  
  # How to verify? Call SendGrid API?
  # Slow and unreliable
end
```

### With Mock Adapter

```elixir
# Easy to test
def test_send_welcome_email do
  user = create_user()
  
  # Use mock, no external dependencies
  Services.SendWelcomeEmail.execute(user, Mocks.EmailService)
  
  # Verify what was sent
  emails = Mocks.EmailService.emails_to(user.email)
  assert length(emails) == 1
  assert emails[0].subject == "Welcome!"
end
```

### Complete Test Example

```elixir
defmodule MyApp.Services.SendWelcomeEmailTest do
  use ExUnit.Case

  setup do
    # Start mock agent to store test emails
    {:ok, _} = Agent.start_link(fn -> [] end, name: :test_emails)
    :ok
  end

  test "sends welcome email to user" do
    user = %{email: "alice@example.com", name: "Alice"}
    
    :ok = Services.SendWelcomeEmail.execute(user, Mocks.EmailService)
    
    emails = Mocks.EmailService.emails_to(user.email)
    assert length(emails) == 1
    assert emails[0].subject == "Welcome!"
  end

  test "handles email sending errors" do
    user = %{email: "alice@example.com"}
    
    # Use a mock that returns an error
    error_mock = Mocks.FailingEmailService
    
    {:error, _reason} = Services.SendWelcomeEmail.execute(user, error_mock)
  end
end
```

---

## Anti-Patterns to Avoid

### ❌ Leaking Adapter Details into Port

```elixir
# WRONG: Port includes adapter-specific methods
defmodule MyApp.Ports.EmailService do
  @callback send_email(...) :: result
  @callback send_via_sendgrid(...) :: result  # ❌ SendGrid-specific
  @callback send_via_aws(...) :: result       # ❌ AWS-specific
end

# RIGHT: Port defines generic interface
defmodule MyApp.Ports.EmailService do
  @callback send_email(to, subject, body) :: result
  @callback send_email_with_template(to, template_id, vars) :: result
end
```

### ❌ Inconsistent Error Types Across Adapters

```elixir
# WRONG: Different adapters return different errors
def Adapters.SendGrid.send_email(...) do
  {:error, {:sendgrid_error, code, message}}  # Different format
end

def Adapters.AWS.send_email(...) do
  {:error, {:aws_error, code, message}}  # Different format
end

# RIGHT: All adapters return same error format
def Adapters.SendGrid.send_email(...) do
  {:error, reason}  # Consistent
end

def Adapters.AWS.send_email(...) do
  {:error, reason}  # Consistent
end
```

### ❌ Port Depends on Adapter

```elixir
# WRONG: Port imports adapter
defmodule MyApp.Ports.EmailService do
  alias Adapters.SendGridEmailService  # ❌ Port shouldn't know adapters
end

# RIGHT: Port is independent
defmodule MyApp.Ports.EmailService do
  # No dependencies on adapters
end
```

---

## Advanced Patterns

### Pattern: Adapter with Fallback

```elixir
defmodule MyApp.Adapters.FallbackEmailService do
  @behaviour MyApp.Ports.EmailService

  @moduledoc """
  Tries primary adapter, falls back to secondary.
  """

  def send_email(to, subject, body) do
    primary = Adapters.SendGridEmailService

    case primary.send_email(to, subject, body) do
      :ok -> :ok
      {:error, _} ->
        # Fallback to secondary
        secondary = Adapters.AWSEmailService
        secondary.send_email(to, subject, body)
    end
  end
end
```

### Pattern: Adapter with Retry Logic

```elixir
defmodule MyApp.Adapters.RetryEmailService do
  @behaviour MyApp.Ports.EmailService

  def send_email(to, subject, body) do
    retry_count = 3

    case do_send_with_retry(to, subject, body, retry_count) do
      :ok -> :ok
      {:error, reason} -> {:error, reason}
    end
  end

  defp do_send_with_retry(to, subject, body, retries) when retries > 0 do
    case Adapters.SendGridEmailService.send_email(to, subject, body) do
      :ok -> :ok
      {:error, reason} ->
        Process.sleep(1000)  # Wait before retry
        do_send_with_retry(to, subject, body, retries - 1)
    end
  end

  defp do_send_with_retry(_to, _subject, _body, 0) do
    {:error, "Max retries exceeded"}
  end
end
```

### Pattern: Adapter Composition

```elixir
defmodule MyApp.Adapters.CompositeEmailService do
  @behaviour MyApp.Ports.EmailService

  @moduledoc """
  Sends to multiple adapters (e.g., email + SMS + push notification).
  """

  def send_email(to, subject, body) do
    email_service = Adapters.SendGridEmailService
    sms_service = Adapters.TwilioSMSService
    push_service = Adapters.FCMPushService

    results = [
      email_service.send_email(to, subject, body),
      sms_service.send_sms(to, body),
      push_service.send_push(to, subject, body)
    ]

    if Enum.all?(results, &(&1 == :ok)) do
      :ok
    else
      errors = Enum.filter(results, &(elem(&1, 0) == :error))
      {:error, "Some notifications failed: #{inspect(errors)}"}
    end
  end
end
```

---

## Migration Path

### Phase 1: No Ports (Tightly Coupled)

```
Service → SendGrid directly
```

### Phase 2: Add Port, One Adapter

```
Service → Port → SendGrid Adapter
```

### Phase 3: Add Mock Adapter

```
Service → Port → SendGrid Adapter
              → Mock Adapter (testing)
```

### Phase 4: Multiple Real Adapters

```
Service → Port → SendGrid Adapter
              → AWS Adapter
              → Mock Adapter
```

---

## Summary

Ports & Adapters enable:
- ✅ Easy testing (mock adapters)
- ✅ Easy swapping (new adapters)
- ✅ Clear contracts (port definitions)
- ✅ Multiple implementations (different adapters)
- ✅ Composability (combine adapters)

Port = Interface = **What** something does
Adapter = Implementation = **How** it does it

Clean separation between them = flexible, testable code.
