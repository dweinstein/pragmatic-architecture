# ex-ai-flows: Real-Time Workflow Builder for AI Agents

## Status

🟢 **Active Development** | **Production** | Last Updated: Dec 2025

## Quick Facts

- **Language/Framework**: Elixir 1.14+ / Phoenix 1.8
- **Team Size**: 1-3 developers
- **Codebase Size**: ~8,000 LOC
- **Timeline**: 6 months from scratch to production
- **Users**: Internal + early adopters
- **Repository**: [Public](https://github.com/ex-ai-flows)

## Project Overview

ex-ai-flows is a web-based workflow builder that lets users design, test, and run AI agent workflows in real-time. It's the canonical example for the Pragmatic Architecture framework.

### The Problem

We needed to build a system that:
1. **Manages complex workflows** with dynamic node types
2. **Executes in real-time** with WebSocket updates
3. **Integrates with multiple AI providers** (OpenAI, Claude, Anthropic, etc.)
4. **Handles state mutations safely** in a concurrent environment
5. **Tests easily** with isolated components
6. **Scales horizontally** with multiple worker processes

Traditional monolithic architectures would've tangled business logic with infrastructure concerns. We needed clean boundaries.

## Architecture Overview

### Layer 1: Domain

**Core concepts**:
- `Workflow` - The workflow definition
- `Node` - An individual step (Agent, Tool, Decision, etc.)
- `Connection` - Links between nodes
- `Execution` - A runtime instance of a workflow
- `ExecutionState` - The mutable state during execution

**Key insight**: Domain objects are immutable, pure Elixir structs. No Ecto schemas, no side effects.

```elixir
defmodule ExAiFlows.Workflow.Domain do
  defstruct [:id, :name, :nodes, :connections, :created_at, :updated_at]

  def validate(workflow) do
    # Pure validation logic
    # Returns :ok or {:error, reason}
  end

  def add_node(workflow, node) do
    # Returns new workflow struct
  end
end
```

### Layer 2: Services

**Services orchestrate**:
- `WorkflowService` - CRUD operations
- `ExecutionService` - Running workflows
- `NodeService` - Validating/managing nodes
- `AdapterService` - Integrating with AI providers

**Key insight**: Services use dependency injection for all external dependencies. This makes testing trivial.

```elixir
defmodule ExAiFlows.WorkflowService do
  def create_workflow(name, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)
    
    with :ok <- validate_name(name),
         workflow = %Workflow{...},
         {:ok, saved} <- repo.insert(workflow) do
      {:ok, saved}
    end
  end
end
```

### Layer 3: Repositories

**Repositories handle persistence**:
- Abstract database access
- Implement Ports (interfaces)
- Return domain objects, not schemas

```elixir
defmodule ExAiFlows.WorkflowRepo do
  @behaviour ExAiFlows.Ports.WorkflowPort

  def get(id) do
    case Repo.get(WorkflowSchema, id) do
      nil -> {:error, :not_found}
      schema -> {:ok, schema_to_domain(schema)}
    end
  end
end
```

### Layer 4: External Integrations (Ports & Adapters)

**Ports define interfaces**:
```elixir
defmodule ExAiFlows.Ports.LLMPort do
  @callback call(prompt, model) :: {:ok, response} | {:error, reason}
end
```

**Adapters implement them**:
```elixir
defmodule ExAiFlows.Adapters.OpenAIAdapter do
  @behaviour ExAiFlows.Ports.LLMPort

  def call(prompt, model) do
    # Real OpenAI call
  end
end

defmodule ExAiFlows.Adapters.MockLLMAdapter do
  @behaviour ExAiFlows.Ports.LLMPort

  def call(_prompt, _model) do
    {:ok, "Mock response"}
  end
end
```

## What Worked Well

### ✅ 1. Pure Domain Logic

**What we did**: Kept all business logic in plain Elixir functions without I/O.

**Why it worked**:
- Tests run instantly (no database needed)
- Logic is easy to understand and verify
- Changes are safe and localized

**Example**: Validating a workflow takes <1ms in tests.

### ✅ 2. Dependency Injection via Options

**What we did**: Services accept optional dependencies via keyword lists.

```elixir
def create_workflow(name, opts \\ []) do
  repo = Keyword.get(opts, :repo, WorkflowRepo)
  # ...
end
```

**Why it worked**:
- Zero test setup boilerplate
- Easy to swap implementations
- Discoverable (all deps are explicit)

**Example**: Tests run without database setup.

### ✅ 3. Port-Based Integration

**What we did**: Define behavior modules for all external dependencies (LLM, Storage, etc.).

**Why it worked**:
- Can swap providers at runtime (for A/B testing)
- Each adapter is testable in isolation
- Adding new provider = 1 new file

**Example**: Added Anthropic support without touching service code.

### ✅ 4. Error Handling with Tagged Tuples

**What we did**: All functions return `{:ok, data}` or `{:error, reason}`.

```elixir
with {:ok, user} <- UserRepo.get(user_id),
     {:ok, workflow} <- validate(user, data),
     {:ok, saved} <- repo.insert(workflow) do
  {:ok, saved}
else
  {:error, :not_found} -> {:error, "User not found"}
  {:error, :invalid} -> {:error, "Workflow invalid"}
end
```

**Why it worked**:
- Errors propagate naturally
- Controllers know how to handle each error type
- No exceptions hiding bugs

### ✅ 5. Testing Strategy (Pyramid)

**What we do**:
- 60% unit tests (domain logic, no setup)
- 30% integration tests (services with mocks)
- 10% E2E tests (real database, WebSockets)

**Why it worked**:
- Fast feedback (unit tests run in <100ms)
- Good coverage (integration tests catch real issues)
- Focused (E2E tests catch integration problems)

**Metrics**:
- Unit test suite: 300ms
- Integration suite: 2s
- Full suite (including E2E): 15s

## What Didn't Work

### ❌ 1. Initial Over-Engineering

**What we did**: Created too many abstraction layers upfront.

**The problem**:
- 5 service layers when we needed 2
- Repositories for things that were never persisted
- Ports for things that were only used once

**How we fixed it**:
- Simplified to 3 core layers (Domain → Service → Repo)
- Removed Ports for internal-only integrations
- Added only when patterns repeated

**Lesson**: Start simple. Add abstractions when patterns emerge.

### ❌ 2. Testing Implementation Details

**What we did**: Tests asserted on internal data structures.

```elixir
# BAD - testing implementation
test "creates order" do
  result = Service.create_order(...)
  assert result.internal_state == %{...}  # ← Wrong
end
```

**The problem**:
- Tests broke when internal structure changed
- Didn't actually test behavior
- Maintenance became a nightmare

**How we fixed it**:
- Test behaviors, not structures
- Assert on observable outcomes

```elixir
# GOOD - testing behavior
test "creates order" do
  {:ok, order} = Service.create_order(...)
  assert order.status == :pending  # ← Correct
end
```

### ❌ 3. Mixing Async and Sync Operations

**What we did**: Called async operations from sync service methods.

```elixir
# BAD - promises in services
def create_workflow(data) do
  Task.async(fn -> LLMAdapter.call(...) end)
  |> Task.await()  # ← Blocking, defeats the purpose
end
```

**The problem**:
- Defeated the purpose of async/await
- Tests had race conditions
- Timeouts were unpredictable

**How we fixed it**:
- Made services async where needed
- Pushed async responsibility to handlers
- Clear boundaries between sync and async code

```elixir
# GOOD - async is explicit
def create_workflow_async(data) do
  Task.Supervisor.async(MyApp.WorkflowSupervisor, fn ->
    Service.create_workflow(data)
  end)
end
```

### ❌ 4. Over-Using LiveView Streams

**What we did**: Put everything in streams for "real-time updates".

**The problem**:
- Streams can't be filtered/searched
- No pagination support
- Memory usage grew with data size

**How we fixed it**:
- Use streams for truly streaming data
- Regular assigns for filtered/paginated data
- Hybrid approach when needed

### ❌ 5. Not Validating Early

**What we did**: Validated data deep in service logic.

```elixir
# BAD - validation in service
def create_workflow(data) do
  # ... 10 lines of code ...
  if valid_name?(data.name) do  # ← Too late
    # ...
  end
end
```

**The problem**:
- Error feedback came late
- Hard to test edge cases
- Errors happened in unexpected places

**How we fixed it**:
- Controller validates shape
- Domain validates rules
- Clear error messages propagate up

## Implementation Details

### Domain Layer

**Key files**:
- `lib/ex_ai_flows/workflow/domain.ex` - Workflow structs
- `lib/ex_ai_flows/execution/domain.ex` - Execution logic
- `lib/ex_ai_flows/node/domain.ex` - Node types and validation

**Testing**:
```elixir
# Pure functions = no setup needed
test "validates workflow" do
  {:ok, _} = Domain.validate(%Workflow{...})
end
```

### Service Layer

**Key files**:
- `lib/ex_ai_flows/workflow_service.ex`
- `lib/ex_ai_flows/execution_service.ex`
- `lib/ex_ai_flows/adapters/` - All adapter implementations

**Dependency Injection**:
```elixir
def create(data, opts \\ []) do
  repo = Keyword.get(opts, :repo, WorkflowRepo)
  llm = Keyword.get(opts, :llm, OpenAIAdapter)
  # ...
end
```

### Repository Layer

**Key files**:
- `lib/ex_ai_flows/repos/workflow_repo.ex`
- `lib/ex_ai_flows/repos/execution_repo.ex`

**Port Implementations**:
```elixir
@behaviour ExAiFlows.Ports.WorkflowPort

def insert(workflow), do: ...
def get(id), do: ...
```

### Testing

**Test organization**:
```
test/
  ex_ai_flows/
    workflow/
      domain_test.exs        # Pure domain
    services/
      workflow_service_test.exs  # With mocks
    repos/
      workflow_repo_test.exs     # With database
    integration/
      workflow_execution_test.exs # E2E
```

## Key Metrics

### Performance

- Domain validation: <1ms
- Service creation: <5ms (with mocks)
- Repository insert: 10-50ms (database dependent)
- Full workflow execution: 100ms - 5s (LLM dependent)

### Quality

- **Test Coverage**: 82%
- **Cyclomatic Complexity**: 3.2 (very low)
- **Code Duplication**: <5%
- **Linting Warnings**: 0

### Team Velocity

- **Feature turnaround**: 2-4 days
- **Refactoring safety**: 95%+ (tests catch issues)
- **Onboarding time**: 1 week to first contribution
- **Bug escape rate**: <2 per 100 features

## Lessons Learned

### 1. Don't Optimize for Abstraction

Start with concrete implementations. Add abstractions (Ports) only when you have 2+ implementations.

### 2. Test Behaviors, Not Structures

Test what the code *does*, not how it's organized internally.

### 3. Errors Should Be Explicit

Use tagged tuples `{:ok, x}` and `{:error, reason}` rather than exceptions for expected failures.

### 4. DI Makes Everything Testable

Explicit dependency injection is worth the small syntax overhead.

### 5. Domain Logic Should Be Boring

If your domain code is interesting, you're probably mixing concerns.

## See Also

- [Domain Layer Example](./CODE_EXAMPLES.md#domain)
- [Service Layer Example](./CODE_EXAMPLES.md#services)
- [Repository Layer Example](./CODE_EXAMPLES.md#repositories)
- [Testing Strategy](./LESSONS_LEARNED.md#testing)
- [Full Documentation](./PRINCIPLES_ADAPTED.md)

## How We Customized the Framework

We took the 12 core principles and adapted them for:
- **Real-time features** (WebSockets, LiveView)
- **Concurrent execution** (OTP processes)
- **AI integrations** (Multiple provider adapters)

See [PRINCIPLES_ADAPTED.md](./PRINCIPLES_ADAPTED.md) for details.

## Next Steps

If you're building with Elixir/Phoenix:

1. **Read** [PRINCIPLES_ADAPTED.md](./PRINCIPLES_ADAPTED.md) - How we customized the framework
2. **Study** [CODE_EXAMPLES.md](./CODE_EXAMPLES.md) - Real code from the project
3. **Review** [LESSONS_LEARNED.md](./LESSONS_LEARNED.md) - Our mistakes and wins

---

**Built with** ❤️ using the Pragmatic Architecture Framework
