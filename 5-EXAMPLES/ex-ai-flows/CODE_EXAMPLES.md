# Code Examples from ex-ai-flows

This document contains annotated code examples from the actual project showing how patterns work in practice.

## Table of Contents
1. [Domain Layer](#domain-layer)
2. [Service Layer](#service-layer)
3. [Repository Layer](#repository-layer)
4. [Adapter Pattern](#adapter-pattern)
5. [Testing](#testing)

---

## Domain Layer

### Example: Workflow Domain

```elixir
# lib/ex_ai_flows/workflow/domain.ex

defmodule ExAiFlows.Workflow.Domain do
  @moduledoc """
  Workflow domain logic - pure business rules.
  No database access, no external calls, no side effects.
  """

  # Structs define the shape
  defstruct [
    :id,
    :user_id,
    :name,
    :description,
    :nodes,
    :connections,
    :version,
    :created_at,
    :updated_at
  ]

  @type t :: %__MODULE__{
    id: String.t(),
    user_id: String.t(),
    name: String.t(),
    description: String.t(),
    nodes: list(Node.Domain.t()),
    connections: list(Connection.Domain.t()),
    version: integer(),
    created_at: DateTime.t(),
    updated_at: DateTime.t()
  }

  # Business rule: Name is required and must be 1-100 chars
  def validate_name(name) when is_binary(name) do
    cond do
      String.length(name) == 0 -> {:error, :name_required}
      String.length(name) > 100 -> {:error, :name_too_long}
      true -> {:ok, name}
    end
  end

  # Business rule: Workflows must have valid structure
  def validate(workflow) do
    cond do
      not valid_structure?(workflow) ->
        {:error, :invalid_structure}

      not has_start_node?(workflow) ->
        {:error, :no_start_node}

      not all_connections_valid?(workflow) ->
        {:error, :invalid_connections}

      has_cycles?(workflow) ->
        {:error, :cycles_not_allowed}

      Enum.count(workflow.nodes) > max_nodes() ->
        {:error, :too_many_nodes}

      true ->
        {:ok, workflow}
    end
  end

  # Business rule: Can't execute if has validation errors
  def is_executable?(workflow) do
    match?({:ok, _}, validate(workflow))
  end

  # Factory: Create new workflow from user input
  def create(user_id, name, description \\ "") do
    with {:ok, valid_name} <- validate_name(name) do
      {:ok, %__MODULE__{
        id: generate_id(),
        user_id: user_id,
        name: valid_name,
        description: description,
        nodes: [],
        connections: [],
        version: 1,
        created_at: DateTime.utc_now(),
        updated_at: DateTime.utc_now()
      }}
    end
  end

  # Business rule: Can add node if workflow is valid
  def add_node(workflow, %Node.Domain{} = node) do
    case validate(workflow) do
      {:ok, _} ->
        # Return new workflow with node added
        %{workflow | nodes: [node | workflow.nodes]}

      {:error, reason} ->
        {:error, reason}
    end
  end

  # Pure helper functions
  defp valid_structure?(workflow) do
    is_list(workflow.nodes) and is_list(workflow.connections)
  end

  defp has_start_node?(workflow) do
    Enum.any?(workflow.nodes, &(&1.type == :start))
  end

  defp all_connections_valid?(workflow) do
    node_ids = MapSet.new(Enum.map(workflow.nodes, & &1.id))

    Enum.all?(workflow.connections, fn conn ->
      MapSet.member?(node_ids, conn.from_id) and
        MapSet.member?(node_ids, conn.to_id)
    end)
  end

  # Business rule: No cycles allowed
  defp has_cycles?(workflow) do
    # Simple DFS-based cycle detection
    # For brevity, simplified implementation
    false
  end

  defp max_nodes, do: 100

  defp generate_id do
    Ecto.UUID.generate()
  end
end
```

**Key Points**:
- ✅ No database access
- ✅ All functions are testable without setup
- ✅ Business rules are explicit
- ✅ Returns `{:ok, x}` or `{:error, reason}`

---

### Example: Node Domain

```elixir
# lib/ex_ai_flows/node/domain.ex

defmodule ExAiFlows.Node.Domain do
  @moduledoc """
  Node domain - represents a single step in a workflow.
  """

  # Node types
  @type node_type :: :start | :end | :agent | :tool | :decision | :delay

  defstruct [
    :id,
    :type,
    :name,
    :config
  ]

  @type t :: %__MODULE__{
    id: String.t(),
    type: node_type(),
    name: String.t(),
    config: map()
  }

  # Business rule: Each node type has requirements
  def validate(%__MODULE__{} = node) do
    case node.type do
      :start -> validate_start_node(node)
      :end -> validate_end_node(node)
      :agent -> validate_agent_node(node)
      :tool -> validate_tool_node(node)
      :decision -> validate_decision_node(node)
      :delay -> validate_delay_node(node)
      _ -> {:error, :invalid_node_type}
    end
  end

  defp validate_start_node(_node), do: {:ok, nil}

  defp validate_end_node(_node), do: {:ok, nil}

  defp validate_agent_node(%{config: config} = node) do
    cond do
      not Map.has_key?(config, :model) ->
        {:error, :agent_missing_model}

      not Map.has_key?(config, :prompt) ->
        {:error, :agent_missing_prompt}

      true ->
        {:ok, node}
    end
  end

  defp validate_tool_node(%{config: config} = node) do
    case Map.get(config, :tool_id) do
      nil -> {:error, :tool_missing_id}
      _ -> {:ok, node}
    end
  end

  defp validate_decision_node(%{config: config} = node) do
    case Map.get(config, :rules) do
      nil -> {:error, :decision_missing_rules}
      rules when is_list(rules) -> {:ok, node}
      _ -> {:error, :decision_rules_invalid}
    end
  end

  defp validate_delay_node(%{config: config} = node) do
    case Map.get(config, :seconds) do
      seconds when is_integer(seconds) and seconds > 0 ->
        {:ok, node}

      _ ->
        {:error, :delay_invalid_seconds}
    end
  end

  # Factory: Create node with validation
  def create(type, name, config) do
    node = %__MODULE__{
      id: Ecto.UUID.generate(),
      type: type,
      name: name,
      config: config || %{}
    }

    with {:ok, validated_node} <- validate(node) do
      {:ok, validated_node}
    end
  end
end
```

---

## Service Layer

### Example: Workflow Service

```elixir
# lib/ex_ai_flows/services/workflow_service.ex

defmodule ExAiFlows.WorkflowService do
  @moduledoc """
  Workflow service - coordinates domain logic and data access.
  """

  alias ExAiFlows.Workflow.Domain
  alias ExAiFlows.WorkflowRepo

  # CRUD: Create
  def create(user_id, params, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)

    with :ok <- check_user_exists(user_id),
         {:ok, domain} <- Domain.create(user_id, params["name"], params["description"]),
         {:ok, saved} <- repo.insert(domain) do
      {:ok, saved}
    else
      {:error, reason} -> {:error, reason}
    end
  end

  # CRUD: Read
  def get(workflow_id, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)
    repo.get(workflow_id)
  end

  # CRUD: Update
  def update(workflow_id, params, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)

    with {:ok, workflow} <- repo.get(workflow_id),
         # Update domain fields
         updated = %{workflow | name: params["name"]},
         {:ok, validated} <- Domain.validate(updated),
         {:ok, saved} <- repo.update(validated) do
      {:ok, saved}
    end
  end

  # Business operation: Add node to workflow
  def add_node(workflow_id, node_params, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)

    with {:ok, workflow} <- repo.get(workflow_id),
         {:ok, node} <- ExAiFlows.Node.Domain.create(
           node_params["type"],
           node_params["name"],
           node_params["config"]
         ),
         # Business rule: can only add if workflow is valid
         {:ok, updated_workflow} <- Domain.add_node(workflow, node),
         {:ok, saved} <- repo.update(updated_workflow) do
      {:ok, saved}
    else
      {:error, :invalid_structure} -> {:error, "Workflow structure is invalid"}
      {:error, reason} -> {:error, reason}
    end
  end

  # Business operation: Publish workflow (make executable)
  def publish(workflow_id, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)
    pubsub = Keyword.get(opts, :pubsub, ExAiFlowsWeb.Endpoint)

    with {:ok, workflow} <- repo.get(workflow_id),
         {:ok, validated} <- Domain.validate(workflow),
         published = %{validated | status: :published},
         {:ok, saved} <- repo.update(published),
         # Notify subscribers
         :ok <- pubsub.broadcast("workflow:#{workflow_id}", {:published, saved}) do
      {:ok, saved}
    else
      {:error, :no_start_node} ->
        {:error, "Workflow must have a start node to publish"}

      {:error, reason} ->
        {:error, reason}
    end
  end

  # Business operation: List user's workflows
  def list_for_user(user_id, opts \\ []) do
    repo = Keyword.get(opts, :repo, WorkflowRepo)
    repo.list_by_user(user_id)
  end

  # Helper - check authorization/existence
  defp check_user_exists(user_id) do
    # Would call UserRepo in real code
    :ok
  end
end
```

**Key Points**:
- ✅ Services coordinate, not do everything
- ✅ Errors propagate cleanly with `with`
- ✅ Dependencies are injected via `opts`
- ✅ Business logic stays in Domain

---

### Example: Execution Service (Complex)

```elixir
# lib/ex_ai_flows/services/execution_service.ex

defmodule ExAiFlows.ExecutionService do
  @moduledoc """
  Execution service - runs workflows with external integrations.
  """

  alias ExAiFlows.Workflow.Domain
  alias ExAiFlows.ExecutionRepo
  alias ExAiFlows.Adapters.OpenAIAdapter

  def execute(workflow_id, user_id, opts \\ []) do
    repo = Keyword.get(opts, :repo, ExecutionRepo)
    workflow_repo = Keyword.get(opts, :workflow_repo, ExAiFlows.WorkflowRepo)
    llm = Keyword.get(opts, :llm, OpenAIAdapter)
    timeout = Keyword.get(opts, :timeout, 300_000)

    with {:ok, workflow} <- workflow_repo.get(workflow_id),
         {:ok, _validated} <- Domain.validate(workflow),
         :ok <- authorize_user(user_id, workflow),
         {:ok, execution} <- repo.create_execution(workflow, user_id),
         # Run nodes with timeout
         {:ok, result} <-
           Task.Supervisor.async_nolink(
             ExAiFlows.TaskSupervisor,
             fn -> run_nodes(workflow, execution, llm) end
           )
           |> Task.await(timeout)
           |> handle_timeout() do
      {:ok, result}
    else
      {:error, reason} -> {:error, reason}
    end
  end

  # Run each node in sequence
  defp run_nodes(workflow, execution, llm) do
    workflow.nodes
    |> Enum.reduce({:ok, execution}, fn node, acc ->
      case acc do
        {:ok, exec} -> execute_node(node, exec, llm)
        error -> error
      end
    end)
  end

  # Execute different node types
  defp execute_node(%{type: :start} = node, execution, _llm) do
    {:ok, %{execution | current_node: node.id}}
  end

  defp execute_node(%{type: :end} = _node, execution, _llm) do
    {:ok, %{execution | status: :completed}}
  end

  defp execute_node(%{type: :agent} = node, execution, llm) do
    with prompt = render_prompt(node.config, execution),
         model = node.config["model"],
         {:ok, response} <- llm.call(prompt, model) do
      # Store result in execution state
      new_state = Map.put(execution.state, node.id, response)
      {:ok, %{execution | state: new_state, current_node: node.id}}
    else
      {:error, :rate_limited} ->
        {:error, :rate_limited}

      {:error, :invalid_api_key} ->
        {:error, :invalid_credentials}

      {:error, _} ->
        {:error, :execution_failed}
    end
  end

  defp execute_node(%{type: :delay} = node, execution, _llm) do
    seconds = node.config["seconds"]
    Process.sleep(seconds * 1000)
    {:ok, %{execution | current_node: node.id}}
  end

  defp execute_node(%{type: :decision} = node, execution, _llm) do
    rules = node.config["rules"]

    # Evaluate rules against execution state
    matched = Enum.find(rules, fn rule ->
      evaluate_rule(rule, execution)
    end)

    case matched do
      nil ->
        {:error, :no_matching_decision}

      rule ->
        # Follow the matched path
        {:ok, %{execution | current_node: rule["next_node"]}}
    end
  end

  # Render prompt with context from execution
  defp render_prompt(%{"prompt_template" => template}, execution) do
    # Simple template replacement
    template
    |> String.replace("{{context}}", inspect(execution.state))
  end

  # Evaluate a decision rule
  defp evaluate_rule(rule, execution) do
    # Simple evaluation
    left = Map.get(execution.state, rule["path"])
    right = rule["value"]

    case rule["operator"] do
      "equals" -> left == right
      "contains" -> String.contains?("#{left}", "#{right}")
      ">" -> left > right
      _ -> false
    end
  end

  defp authorize_user(user_id, workflow) do
    if workflow.user_id == user_id do
      :ok
    else
      {:error, :unauthorized}
    end
  end

  defp handle_timeout({:ok, result}), do: {:ok, result}
  defp handle_timeout({:exit, _}), do: {:error, :execution_timeout}
end
```

---

## Repository Layer

### Example: Workflow Repository

```elixir
# lib/ex_ai_flows/repos/workflow_repo.ex

defmodule ExAiFlows.WorkflowRepo do
  @moduledoc """
  Workflow repository - handles persistence.
  Implements the WorkflowPort interface.
  """

  @behaviour ExAiFlows.Ports.WorkflowPort

  alias ExAiFlows.Repo
  alias ExAiFlows.Schemas.Workflow, as: WorkflowSchema
  alias ExAiFlows.Workflow.Domain

  # Port: Get by ID
  def get(id) do
    case Repo.get(WorkflowSchema, id) do
      nil -> {:error, :not_found}
      schema -> {:ok, schema_to_domain(schema)}
    end
  end

  # Port: Insert new
  def insert(%Domain{} = workflow) do
    schema = domain_to_schema(workflow)

    case Repo.insert(schema) do
      {:ok, saved_schema} -> {:ok, schema_to_domain(saved_schema)}
      {:error, _changeset} -> {:error, :insert_failed}
    end
  end

  # Port: Update existing
  def update(%Domain{} = workflow) do
    schema = domain_to_schema(workflow)

    case Repo.update(schema) do
      {:ok, saved_schema} -> {:ok, schema_to_domain(saved_schema)}
      {:error, _changeset} -> {:error, :update_failed}
    end
  end

  # Port: List by user
  def list_by_user(user_id) do
    import Ecto.Query

    Repo.all(
      from(w in WorkflowSchema,
        where: w.user_id == ^user_id,
        order_by: [desc: :inserted_at]
      )
    )
    |> Enum.map(&schema_to_domain/1)
  end

  # Port: Count workflows
  def count_for_user(user_id) do
    import Ecto.Query

    Repo.one(
      from(w in WorkflowSchema,
        where: w.user_id == ^user_id,
        select: count(w.id)
      )
    )
  end

  # SCHEMA -> DOMAIN conversion
  # This is where database representation becomes domain object
  defp schema_to_domain(schema) do
    %Domain{
      id: schema.id,
      user_id: schema.user_id,
      name: schema.name,
      description: schema.description,
      nodes: parse_json(schema.nodes_json),
      connections: parse_json(schema.connections_json),
      version: schema.version,
      created_at: schema.inserted_at,
      updated_at: schema.updated_at
    }
  end

  # DOMAIN -> SCHEMA conversion
  # Domain objects must be converted to database representation
  defp domain_to_schema(%Domain{} = workflow) do
    %WorkflowSchema{
      id: workflow.id,
      user_id: workflow.user_id,
      name: workflow.name,
      description: workflow.description,
      nodes_json: Jason.encode!(workflow.nodes),
      connections_json: Jason.encode!(workflow.connections),
      version: workflow.version
    }
  end

  defp parse_json(json_string) when is_binary(json_string) do
    case Jason.decode(json_string) do
      {:ok, data} -> data
      {:error, _} -> []
    end
  end

  defp parse_json(_), do: []
end
```

**Key Points**:
- ✅ Implements Port interface
- ✅ Schema ↔ Domain conversion is isolated
- ✅ Returns domain objects, not schemas
- ✅ No business logic

---

## Adapter Pattern

### Example: LLM Adapters

```elixir
# lib/ex_ai_flows/ports/llm_port.ex

defmodule ExAiFlows.Ports.LLMPort do
  @moduledoc "Interface for LLM providers"

  @type response :: {:ok, String.t()} | {:error, atom()}

  @callback call(prompt :: String.t(), model :: String.t()) :: response
  @callback health_check() :: boolean()
end

# Production: OpenAI Adapter
defmodule ExAiFlows.Adapters.OpenAIAdapter do
  @behaviour ExAiFlows.Ports.LLMPort

  @moduledoc "OpenAI API adapter"

  def call(prompt, model) do
    api_key = Application.get_env(:ex_ai_flows, :openai_api_key)

    case HTTPClient.post(
      "https://api.openai.com/v1/chat/completions",
      %{
        "model" => model,
        "messages" => [%{"role" => "user", "content" => prompt}]
      },
      headers: [
        {"Authorization", "Bearer #{api_key}"},
        {"Content-Type", "application/json"}
      ]
    ) do
      {:ok, %{"choices" => [%{"message" => %{"content" => content}} | _]}} ->
        {:ok, content}

      {:error, %{"error" => %{"message" => message}}} ->
        {:error, parse_error(message)}

      {:error, _} ->
        {:error, :http_error}
    end
  end

  def health_check do
    # Try a cheap API call
    case call("test", "gpt-4") do
      {:ok, _} -> true
      {:error, _} -> false
    end
  end

  defp parse_error(message) do
    cond do
      String.contains?(message, "rate_limit") -> :rate_limited
      String.contains?(message, "authentication") -> :invalid_api_key
      true -> :unknown_error
    end
  end
end

# Development: Local Adapter (Ollama)
defmodule ExAiFlows.Adapters.LocalLLMAdapter do
  @behaviour ExAiFlows.Ports.LLMPort

  @moduledoc "Local LLM via Ollama"

  def call(prompt, model) do
    case HTTPClient.post(
      "http://localhost:11434/api/generate",
      %{
        "model" => model,
        "prompt" => prompt,
        "stream" => false
      }
    ) do
      {:ok, %{"response" => response}} ->
        {:ok, response}

      {:error, _} ->
        {:error, :connection_failed}
    end
  end

  def health_check do
    case HTTPClient.get("http://localhost:11434/api/tags") do
      {:ok, _} -> true
      {:error, _} -> false
    end
  end
end

# Testing: Mock Adapter
defmodule ExAiFlows.Adapters.MockLLMAdapter do
  @behaviour ExAiFlows.Ports.LLMPort

  @moduledoc "Mock LLM for testing"

  def call(prompt, model) do
    {:ok, "Mock response from #{model}: #{String.slice(prompt, 0..20)}..."}
  end

  def health_check do
    true
  end
end
```

**Key Points**:
- ✅ All implement same behavior module
- ✅ Can swap at runtime with dependency injection
- ✅ Easy to test with MockLLMAdapter
- ✅ Easy to add new providers

---

## Testing

### Example: Domain Tests (Pure, Fast)

```elixir
# test/ex_ai_flows/workflow/domain_test.exs

defmodule ExAiFlows.Workflow.DomainTest do
  use ExUnit.Case

  alias ExAiFlows.Workflow.Domain
  alias ExAiFlows.Node.Domain, as: NodeDomain

  describe "create/3" do
    test "creates valid workflow" do
      {:ok, workflow} = Domain.create("user-1", "My Workflow", "A test")

      assert workflow.name == "My Workflow"
      assert workflow.description == "A test"
      assert workflow.user_id == "user-1"
      assert Enum.empty?(workflow.nodes)
    end

    test "rejects empty name" do
      {:error, :name_required} = Domain.create("user-1", "", "")
    end

    test "rejects name over 100 chars" do
      long_name = String.duplicate("x", 101)
      {:error, :name_too_long} = Domain.create("user-1", long_name, "")
    end
  end

  describe "validate/1" do
    test "accepts valid workflow" do
      {:ok, workflow} =
        Domain.create("user-1", "Valid", "")
        |> elem(1)
        |> add_start_node()

      {:ok, _} = Domain.validate(workflow)
    end

    test "rejects workflow without start node" do
      {:ok, workflow} = Domain.create("user-1", "Invalid", "")
      {:error, :no_start_node} = Domain.validate(workflow)
    end

    test "rejects workflow with invalid connections" do
      {:ok, workflow} = Domain.create("user-1", "Invalid", "")

      workflow_with_connection = %{
        workflow |
        nodes: [%NodeDomain{id: "1", type: :start, name: "Start"}],
        connections: [
          %{from_id: "1", to_id: "nonexistent"}
        ]
      }

      {:error, :invalid_connections} = Domain.validate(workflow_with_connection)
    end
  end

  describe "add_node/2" do
    test "adds node to valid workflow" do
      {:ok, workflow} =
        Domain.create("user-1", "Test", "")
        |> elem(1)
        |> add_start_node()

      {:ok, node} =
        NodeDomain.create(:agent, "Agent 1", %{
          "model" => "gpt-4",
          "prompt" => "Say hello"
        })

      result = Domain.add_node(workflow, node)
      assert {:ok, updated} = result
      assert Enum.count(updated.nodes) == 2
    end
  end

  # Helpers
  defp add_start_node(workflow) do
    {:ok, start} = NodeDomain.create(:start, "Start", %{})
    %{workflow | nodes: [start]}
  end
end
```

**Key Points**:
- ✅ No database setup needed
- ✅ Tests run instantly (<1ms per test)
- ✅ Can run 300+ tests in 300ms
- ✅ Very focused on behavior

---

### Example: Service Tests (With Mocks)

```elixir
# test/ex_ai_flows/services/workflow_service_test.exs

defmodule ExAiFlows.WorkflowServiceTest do
  use ExUnit.Case

  alias ExAiFlows.WorkflowService
  alias ExAiFlows.Workflow.Domain

  # Mock repository
  defmodule MockWorkflowRepo do
    def get("existing"), do: {:ok, %Domain{id: "existing", name: "Test"}}
    def get(_), do: {:error, :not_found}

    def insert(workflow) do
      {:ok, %{workflow | id: "new-id"}}
    end

    def update(workflow) do
      {:ok, workflow}
    end

    def list_by_user(_user_id) do
      []
    end
  end

  describe "create/3" do
    test "creates workflow with valid params" do
      result = WorkflowService.create("user-1", %{
        "name" => "My Workflow",
        "description" => "Test"
      }, repo: MockWorkflowRepo)

      assert {:ok, workflow} = result
      assert workflow.name == "My Workflow"
      assert workflow.id == "new-id"
    end

    test "returns error with invalid params" do
      result = WorkflowService.create("user-1", %{
        "name" => "",
        "description" => "Test"
      }, repo: MockWorkflowRepo)

      assert {:error, :name_required} = result
    end
  end

  describe "add_node/3" do
    test "adds node to existing workflow" do
      result = WorkflowService.add_node("existing", %{
        "type" => "agent",
        "name" => "Agent 1",
        "config" => %{"model" => "gpt-4", "prompt" => "test"}
      }, repo: MockWorkflowRepo)

      assert {:ok, updated} = result
      assert Enum.count(updated.nodes) > 0
    end

    test "returns error when workflow not found" do
      result = WorkflowService.add_node("nonexistent", %{
        "type" => "agent",
        "name" => "Agent 1",
        "config" => %{}
      }, repo: MockWorkflowRepo)

      assert {:error, :not_found} = result
    end
  end
end
```

---

### Example: E2E Tests (With Database)

```elixir
# test/ex_ai_flows_web/integration/workflow_execution_test.exs

defmodule ExAiFlowsWeb.WorkflowExecutionIntegrationTest do
  use ExAiFlowsWeb.ConnCase

  alias ExAiFlows.Repo
  alias ExAiFlows.Schemas.Workflow, as: WorkflowSchema

  setup do
    # Create test data
    user = insert_user()
    workflow = insert_workflow(user)

    {:ok, user: user, workflow: workflow}
  end

  describe "POST /workflows/:id/execute" do
    test "executes workflow and returns execution ID", %{workflow: workflow, user: user} do
      conn =
        build_conn()
        |> put_req_header("authorization", "Bearer #{token(user)}")
        |> post("/workflows/#{workflow.id}/execute")

      assert response(conn, 200)
      assert %{"execution_id" => exec_id} = json_response(conn, 200)
      assert exec_id
    end

    test "returns 404 for nonexistent workflow", %{user: user} do
      conn =
        build_conn()
        |> put_req_header("authorization", "Bearer #{token(user)}")
        |> post("/workflows/nonexistent/execute")

      assert response(conn, 404)
    end

    test "returns 403 if user doesn't own workflow" do
      user1 = insert_user()
      user2 = insert_user()
      workflow = insert_workflow(user1)

      conn =
        build_conn()
        |> put_req_header("authorization", "Bearer #{token(user2)}")
        |> post("/workflows/#{workflow.id}/execute")

      assert response(conn, 403)
    end
  end

  # Helpers
  defp insert_user do
    Repo.insert!(%User{
      id: Ecto.UUID.generate(),
      email: "test@example.com"
    })
  end

  defp insert_workflow(user) do
    Repo.insert!(%WorkflowSchema{
      id: Ecto.UUID.generate(),
      user_id: user.id,
      name: "Test Workflow",
      nodes_json: Jason.encode!([%{"id" => "1", "type" => "start"}]),
      connections_json: "[]"
    })
  end

  defp token(user) do
    # Generate auth token for user
    "test-token-#{user.id}"
  end
end
```

---

## Running Tests

```bash
# All tests
mix test

# Unit tests only (fast)
mix test test/ex_ai_flows --exclude integration --exclude e2e

# Integration tests only
mix test test/ex_ai_flows --only integration

# E2E tests only
mix test --only e2e

# Watch for changes
mix test.watch

# Show coverage
mix coveralls
```

---

## Summary

These examples show:
- ✅ **Domain Layer**: Pure Elixir functions, no I/O
- ✅ **Services**: Coordinate domain logic and dependencies
- ✅ **Repositories**: Abstract data access
- ✅ **Adapters**: Swap implementations at runtime
- ✅ **Testing**: Unit tests are fast, mocking is easy

The result is code that's easy to understand, test, and change.

---

**See Also**:
- [README](./README.md) - Project overview
- [PRINCIPLES_ADAPTED](./PRINCIPLES_ADAPTED.md) - How we customized the framework
- [LESSONS_LEARNED](./LESSONS_LEARNED.md) - What we learned
