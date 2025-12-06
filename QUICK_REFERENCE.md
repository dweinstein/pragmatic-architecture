# Quick Reference: Pragmatic Architecture in 5 Minutes

## The Layered Model

```
                 ┌─────────────────┐
                 │  HTTP, CLI, etc │  ← Entry points
                 └────────┬────────┘
                          │
                 ┌────────▼────────┐
                 │    Services     │  ← Orchestrate
                 │  (No I/O, just  │
                 │ choreography)   │
                 └────────┬────────┘
                          │
                 ┌────────▼────────┐
                 │     Domain      │  ← Pure logic
                 │  (No side       │
                 │   effects)      │
                 └────────┬────────┘
                          │
                 ┌────────▼────────┐
                 │ Infrastructure  │  ← I/O & effects
                 │ (DB, APIs,      │
                 │  files, etc)    │
                 └─────────────────┘
```

## The 12 Principles (Compressed)

| # | Principle | Definition | Why |
|---|-----------|-----------|-----|
| 1 | Domain Independent | Business logic ≠ frameworks | Test without mocks |
| 2 | Effects Explicit | I/O is obvious, injected | No hidden dependencies |
| 3 | Errors Categorized | Validation ≠ Infrastructure | Handle each type correctly |
| 4 | Data Structures Clear | Types, docs, examples | Prevent silent bugs |
| 5 | Services Orchestrate | Services ≠ Domain | Reuse logic, multiple interfaces |
| 6 | Infrastructure Isolated | DB behind interface | Swap implementations |
| 7 | Ports Enable Swapping | Depend on interfaces | Test with mocks, deploy with real |
| 8 | Testing Drives Design | No external deps in tests | Cheap, fast tests |
| 9 | Observability Built-In | Logging, tracing, monitoring | Debug without code changes |
| 10 | Concurrency Explicit | Say what's concurrent | No race conditions |
| 11 | Evolution Path Clear | Growth doesn't break design | Monolith → Microservices |
| 12 | Trade-Offs Explicit | Document decisions | Future developers understand why |

## Elixir Patterns

### Domain (Pure)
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

### Service (Orchestration)
```elixir
defmodule Services.CreateUser do
  def execute(email, user_repo, mail_service) do
    with :ok <- Domain.User.validate_email(email),
         {:ok, user} <- user_repo.create(email),
         {:ok, _} <- mail_service.send_verification(user.email) do
      {:ok, user}
    else
      {:error, reason} -> {:error, reason}
    end
  end
end
```

### Repository (Infrastructure)
```elixir
defmodule Adapters.UserRepository do
  def create(email) do
    {:ok, Repo.insert!(%User{email: email})}
  end
end
```

### Port (Interface)
```elixir
defmodule Ports.UserRepository do
  @callback create(email :: string) :: {:ok, map} | {:error, atom}
  @callback get_by_email(email :: string) :: {:ok, map} | {:error, atom}
end
```

## Ruby Patterns

### Domain (Pure)
```ruby
module Domain::User
  def self.validate_email(email)
    email.include?("@") ? :ok : [:error, :invalid_email]
  end
end
```

### Service (Orchestration)
```ruby
class Services::CreateUser
  def initialize(user_repo, mail_service)
    @user_repo = user_repo
    @mail_service = mail_service
  end

  def execute(email)
    return [:error, :invalid_email] unless Domain::User.validate_email(email) == :ok
    
    user = @user_repo.create(email)
    @mail_service.send_verification(user.email)
    [:ok, user]
  end
end
```

### Repository (Infrastructure)
```ruby
class Adapters::UserRepository
  def create(email)
    [:ok, User.create!(email: email)]
  end
end
```

## Python Patterns

### Domain (Pure)
```python
class User:
    @staticmethod
    def validate_email(email):
        if "@" in email:
            return ("ok", None)
        return ("error", "invalid_email")
```

### Service (Orchestration)
```python
class CreateUserService:
    def __init__(self, user_repo, mail_service):
        self.user_repo = user_repo
        self.mail_service = mail_service

    def execute(self, email):
        status, error = User.validate_email(email)
        if status == "error":
            return ("error", error)
        
        user = self.user_repo.create(email)
        self.mail_service.send_verification(user.email)
        return ("ok", user)
```

## Testing Examples

### Unit Test (Domain)
```elixir
test "validates email format" do
  assert :ok = Domain.User.validate_email("valid@example.com")
  assert {:error, :invalid_email} = Domain.User.validate_email("invalid")
end
```

### Integration Test (Service)
```elixir
test "creates user with verification email" do
  user_repo = MockUserRepository.success()
  mail_service = MockMailService.success()
  
  {:ok, user} = Services.CreateUser.execute(
    "alice@example.com",
    user_repo,
    mail_service
  )
  
  assert user.email == "alice@example.com"
  assert mail_service.called?(:send_verification)
end
```

## Starting Your Own Migration

### Step 1: Audit (2-4 hours)
```bash
cp 1-ASSESS/AUDIT_TEMPLATE.md MY_PROJECT_AUDIT.md
# Fill out the template
```

### Step 2: Plan (4-8 hours)
```bash
cp 2-PLAN/MIGRATION_TEMPLATE.md MY_PROJECT_PLAN.md
# Fill out based on audit
```

### Step 3: Implement (Varies)
- Phase 1: Extract domain logic
- Phase 2: Add service layer
- Phase 3: Add repositories
- Phase 4: Add tests
- Phase 5: Improve observability

### Step 4: Iterate
- Measure improvements
- Refine phases
- Celebrate wins

## Common Questions

**Q: Do I need all 12 principles?**
A: Start with #1, #5, #8. That's 80% of the value.

**Q: How long does this take?**
A: Depends on codebase size. 1-4 weeks for most projects.

**Q: Can I do this incrementally?**
A: Yes. One module at a time.

**Q: What if my language doesn't have behaviors/traits?**
A: Use interfaces, abstract classes, or documentation.

**Q: Will this make my code slower?**
A: Negligible impact (<5%). Better code > slightly slower.

**Q: What if my team is just one person?**
A: Still valuable. You'll understand your code better in 3 months.

## Red Flags (Current Architecture Problems)

🚩 Business logic directly imports database libraries
🚩 Tests require a running database
🚩 All errors return the same type
🚩 Functions have 3+ responsibilities
🚩 Can't reuse logic from different entry points
🚩 No idea what data flows where
🚩 Adding features breaks unrelated tests
🚩 Performance issues with no visibility
🚩 Concurrency causes mysterious bugs
🚩 New team members are lost for weeks

## Green Flags (Good Architecture)

✅ Domain logic is pure functions
✅ Unit tests run in milliseconds
✅ Errors are specific (validation, domain, infrastructure)
✅ Each function has one clear job
✅ Logic works from HTTP, CLI, and jobs
✅ Data shapes are documented with examples
✅ Tests mock external systems
✅ Logs show what's happening
✅ Concurrent code is explicit
✅ New features take same time as month 1

## Resources

- **Full principles**: `0-CORE/PRINCIPLES.md`
- **Philosophy**: `0-CORE/PHILOSOPHY.md`
- **Audit template**: `1-ASSESS/AUDIT_TEMPLATE.md`
- **Migration template**: `2-PLAN/MIGRATION_TEMPLATE.md`
- **Real examples**: `5-EXAMPLES/`
- **Language guides**: `4-LANGUAGE-SPECIFIC/`

## Decision Tree

```
Is this a production system?
├─ No → Don't over-engineer it
└─ Yes
   Is your team >1 person?
   ├─ No → Apply selectively
   └─ Yes
      Will it live >6 months?
      ├─ No → Maybe skip some
      └─ Yes → Apply all 12 principles

Is testing hard right now?
├─ Yes → Principle #1, #5, #8 are urgent
└─ No → Implement gradually

Are errors hard to debug?
├─ Yes → Principle #3 is urgent
└─ No → Implement gradually

Do you have multiple entry points?
├─ Yes → Principle #5 is urgent
└─ No → Implement gradually
```

## Success in 30 Days

- Week 1: Read PRINCIPLES.md + PHILOSOPHY.md
- Week 2: Run AUDIT_TEMPLATE.md with your team
- Week 3: Create migration plan with top 3 principles
- Week 4: Start Phase 1 (e.g., extract domain logic)

At end of week 4, you'll see:
- Easier unit testing
- Clearer code
- Better error handling
- Foundation for future growth

That's worth the effort.
