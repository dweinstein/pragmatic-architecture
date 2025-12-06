# Ruby Pragmatic Architecture Patterns

## Overview

This guide covers language-specific patterns for implementing the Pragmatic Architecture framework in Ruby, with a focus on Rails applications. Ruby's metaprogramming capabilities, flexible syntax, and mature gem ecosystem make it well-suited to clean architecture.

## Core Language Features

### Classes and Modules for Organization

Ruby uses classes and modules to organize domain logic:

```ruby
module Users
  class User
    attr_reader :id, :email, :password

    def initialize(id:, email:, password:)
      @id = id
      @email = email
      @password = password
    end

    def valid?
      valid_email? && valid_password?
    end

    private

    def valid_email?
      email.include?('@')
    end

    def valid_password?
      password.length >= 8
    end
  end
end
```

### Using Service Objects

Service objects encapsulate business logic:

```ruby
class CreateOrderService
  def initialize(user_id:, items:, payment_service: StripePaymentService.new)
    @user_id = user_id
    @items = items
    @payment_service = payment_service
  end

  def call
    user = UserRepository.new.find(@user_id)
    return failure("User not found") if user.nil?

    total = calculate_total(@items)
    charge = @payment_service.charge(user.payment_method_id, total)
    return failure("Payment declined") if charge[:error]

    order = create_order(user, @items, total)
    success(order)
  end

  private

  def calculate_total(items)
    items.sum { |item| item[:price] * item[:quantity] }
  end

  def create_order(user, items, total)
    OrderRepository.new.insert(
      user_id: user.id,
      items: items,
      total: total,
      status: :pending
    )
  end

  def success(data)
    { ok: true, data: data }
  end

  def failure(error)
    { ok: false, error: error }
  end
end

# Usage
result = CreateOrderService.new(user_id: 1, items: items).call
if result[:ok]
  puts "Order created: #{result[:data]}"
else
  puts "Error: #{result[:error]}"
end
```

## Pattern Structure

### Domain Module

Domain modules contain business logic:

```ruby
module Orders
  class Order
    attr_reader :id, :user_id, :items, :total, :status

    def initialize(id:, user_id:, items:, total:, status: :pending)
      @id = id
      @user_id = user_id
      @items = items
      @total = total
      @status = status
    end

    def calculate_total
      @items.sum { |item| item[:price] * item[:quantity] }
    end

    def apply_discount(percent)
      raise "Invalid discount" if percent < 0 || percent > 100
      @total * (1 - percent / 100.0)
    end

    def eligible_for_free_shipping?
      @total > 100
    end

    def self.create(user_id:, items:)
      new(
        id: SecureRandom.uuid,
        user_id: user_id,
        items: items,
        total: calculate_total_for(items),
        status: :pending
      )
    end

    private

    def self.calculate_total_for(items)
      items.sum { |item| item[:price] * item[:quantity] }
    end
  end
end
```

### Service Layer

Services orchestrate domain logic and manage dependencies:

```ruby
class OrderService
  def initialize(
    user_repo: UserRepository.new,
    order_repo: OrderRepository.new,
    payment_adapter: StripePaymentService.new
  )
    @user_repo = user_repo
    @order_repo = order_repo
    @payment_adapter = payment_adapter
  end

  def create_order(user_id, items)
    user = @user_repo.find(user_id)
    return { error: "User not found" } if user.nil?

    total = Orders::Order.calculate_total_for(items)

    charge_result = @payment_adapter.charge(user.payment_method_id, total)
    return { error: "Payment declined" } unless charge_result[:ok]

    order = Orders::Order.create(user_id: user_id, items: items)
    saved_order = @order_repo.insert(order)

    { ok: true, data: saved_order }
  rescue StandardError => e
    { error: "Internal server error" }
  end

  def apply_discount_code(order_id, code)
    order = @order_repo.find(order_id)
    return { error: "Order not found" } if order.nil?

    discount = DiscountService.validate_code(code)
    return { error: "Invalid discount code" } if discount.nil?

    new_total = order.apply_discount(discount[:percent])
    updated_order = @order_repo.update(order.id, total: new_total)

    { ok: true, data: updated_order }
  rescue StandardError => e
    { error: e.message }
  end
end
```

### Repository Pattern

Repositories abstract data access:

```ruby
class OrderRepository
  def find(id)
    record = Order.find_by(id: id)
    return nil if record.nil?
    to_domain(record)
  end

  def insert(order)
    record = Order.create!(
      id: order.id,
      user_id: order.user_id,
      items: order.items,
      total: order.total,
      status: order.status
    )
    to_domain(record)
  rescue ActiveRecord::RecordInvalid => e
    raise "Insert failed: #{e.message}"
  end

  def update(id, attributes)
    record = Order.find(id)
    record.update!(attributes)
    to_domain(record)
  rescue ActiveRecord::RecordNotFound
    raise "Order not found"
  rescue ActiveRecord::RecordInvalid => e
    raise "Update failed: #{e.message}"
  end

  def list_by_user(user_id)
    Order.where(user_id: user_id).map { |record| to_domain(record) }
  end

  private

  def to_domain(record)
    Orders::Order.new(
      id: record.id,
      user_id: record.user_id,
      items: record.items,
      total: record.total,
      status: record.status.to_sym
    )
  end
end
```

### Port Interface (Abstraction)

Ruby doesn't have interfaces, but modules define contracts:

```ruby
module PaymentPort
  def charge(payment_method_id, amount)
    raise NotImplementedError
  end

  def refund(charge_id, amount)
    raise NotImplementedError
  end
end
```

### Adapter Pattern

Adapters implement ports for external services:

```ruby
class StripePaymentService
  include PaymentPort

  def charge(payment_method_id, amount)
    response = Stripe::Charge.create(
      amount: (amount * 100).to_i,
      currency: 'usd',
      source: payment_method_id
    )
    { ok: true, id: response.id, amount: response.amount / 100.0 }
  rescue Stripe::CardError => e
    { ok: false, error: e.message }
  end

  def refund(charge_id, amount)
    response = Stripe::Refund.create(charge: charge_id, amount: (amount * 100).to_i)
    { ok: true, id: response.id, amount: response.amount / 100.0 }
  rescue Stripe::InvalidRequestError => e
    { ok: false, error: e.message }
  end
end

class MockPaymentService
  include PaymentPort

  def charge(payment_method_id, amount)
    { ok: true, id: "mock-#{SecureRandom.hex(8)}", amount: amount }
  end

  def refund(charge_id, amount)
    { ok: true, id: "mock-refund-#{charge_id}", amount: amount }
  end
end
```

## Testing Strategy

### Unit Tests (Domain)

Test pure domain logic with no dependencies:

```ruby
require 'test_helper'

class OrderTest < Minitest::Test
  def test_calculate_total
    items = [
      { price: 10.0, quantity: 2 },
      { price: 5.0, quantity: 1 }
    ]
    order = Orders::Order.new(id: "1", user_id: "1", items: items, total: 0)
    assert_equal 25.0, order.calculate_total
  end

  def test_apply_discount
    order = Orders::Order.new(
      id: "1",
      user_id: "1",
      items: [],
      total: 100.0
    )
    result = order.apply_discount(10)
    assert_equal 90.0, result
  end

  def test_apply_discount_invalid
    order = Orders::Order.new(
      id: "1",
      user_id: "1",
      items: [],
      total: 100.0
    )
    assert_raises(RuntimeError) { order.apply_discount(-10) }
  end

  def test_eligible_for_free_shipping
    order = Orders::Order.new(
      id: "1",
      user_id: "1",
      items: [],
      total: 150.0
    )
    assert order.eligible_for_free_shipping?
  end
end
```

### Integration Tests (Service)

Mock dependencies and test orchestration:

```ruby
require 'test_helper'

class OrderServiceTest < Minitest::Test
  def setup
    @service = OrderService.new(
      user_repo: MockUserRepository.new,
      order_repo: MockOrderRepository.new,
      payment_adapter: MockPaymentService.new
    )
  end

  def test_create_order_success
    result = @service.create_order(1, [{ price: 10.0, quantity: 1 }])
    
    assert result[:ok]
    assert_equal 10.0, result[:data].total
  end

  def test_create_order_user_not_found
    result = @service.create_order(999, [{ price: 10.0, quantity: 1 }])
    
    refute result[:ok]
    assert_equal "User not found", result[:error]
  end

  def test_apply_discount_code
    result = @service.apply_discount_code(1, "SAVE10")
    
    assert result[:ok]
  end
end

class MockUserRepository
  def find(id)
    return nil if id == 999
    Users::User.new(
      id: id,
      email: "test@example.com",
      payment_method_id: "pm_test"
    )
  end
end

class MockOrderRepository
  def find(id)
    Orders::Order.new(
      id: id,
      user_id: 1,
      items: [],
      total: 50.0
    )
  end

  def insert(order)
    order
  end

  def update(id, attributes)
    Orders::Order.new(
      id: id,
      user_id: 1,
      items: [],
      total: attributes[:total]
    )
  end
end
```

## Dependency Injection

### Constructor Injection

Inject dependencies through the constructor:

```ruby
class OrderService
  def initialize(
    user_repo: UserRepository.new,
    order_repo: OrderRepository.new,
    payment_adapter: StripePaymentService.new
  )
    @user_repo = user_repo
    @order_repo = order_repo
    @payment_adapter = payment_adapter
  end

  # Usage in methods
end

# In production
service = OrderService.new

# In tests
service = OrderService.new(
  user_repo: MockUserRepository.new,
  payment_adapter: MockPaymentService.new
)
```

### Container Pattern

Use a container for complex dependency graphs:

```ruby
class Container
  @instances = {}

  def self.register(key, &block)
    @instances[key] = block
  end

  def self.resolve(key)
    @instances[key].call
  end
end

# Register dependencies
Container.register(:user_repo) { UserRepository.new }
Container.register(:order_repo) { OrderRepository.new }
Container.register(:payment_adapter) { StripePaymentService.new }
Container.register(:order_service) do
  OrderService.new(
    user_repo: Container.resolve(:user_repo),
    order_repo: Container.resolve(:order_repo),
    payment_adapter: Container.resolve(:payment_adapter)
  )
end

# Usage
service = Container.resolve(:order_service)
```

## Error Handling

### Domain-Level Errors

Domain classes raise specific exceptions:

```ruby
module Orders
  class InvalidDiscount < StandardError; end
  class InvalidOrder < StandardError; end

  class Order
    def apply_discount(percent)
      raise InvalidDiscount, "Percent must be 0-100" unless percent.between?(0, 100)
      @total * (1 - percent / 100.0)
    end
  end
end
```

### Service-Level Error Translation

Services catch domain exceptions and translate them:

```ruby
class OrderService
  def create_order(user_id, items)
    user = @user_repo.find(user_id)
    return { error: "User not found" } if user.nil?

    begin
      order = Orders::Order.create(user_id: user_id, items: items)
      @order_repo.insert(order)
      { ok: true, data: order }
    rescue Orders::InvalidOrder => e
      { error: e.message }
    rescue StandardError => e
      { error: "Internal server error" }
    end
  end
end
```

### HTTP-Level Responses (Controller)

Controllers translate service results to HTTP responses:

```ruby
class OrdersController < ApplicationController
  def create
    result = OrderService.new.create_order(params[:user_id], params[:items])

    if result[:ok]
      render json: { status: "ok", order: result[:data] }
    else
      render json: { error: result[:error] }, status: :bad_request
    end
  rescue StandardError => e
    render json: { error: "Internal server error" }, status: :internal_server_error
  end
end
```

## Rails Integration

### Organizing Rails Apps

Use services and repositories to keep controllers thin:

```ruby
# app/services/order_service.rb
class OrderService
  def initialize(repo: OrderRepository.new)
    @repo = repo
  end

  def create_order(user_id, items)
    # Business logic
  end
end

# app/repositories/order_repository.rb
class OrderRepository
  def find(id)
    Order.find(id)
  end

  def insert(order)
    Order.create!(order.to_hash)
  end
end

# app/controllers/orders_controller.rb
class OrdersController < ApplicationController
  def create
    result = OrderService.new.create_order(params[:user_id], params[:items])
    
    if result[:ok]
      render json: result[:data]
    else
      render json: { error: result[:error] }, status: :bad_request
    end
  end
end
```

### Using Rails Concerns for Shared Behavior

```ruby
module Timestampable
  included do
    attr_reader :created_at, :updated_at
  end

  def initialize(**attrs)
    super
    @created_at = Time.current
    @updated_at = Time.current
  end

  def updated_at=(time)
    @updated_at = time
  end
end

class Order
  include Timestampable

  attr_reader :id, :user_id, :items, :total, :status

  def initialize(id:, user_id:, items:, total:, status: :pending)
    super
    @id = id
    @user_id = user_id
    @items = items
    @total = total
    @status = status
  end
end
```

## Ruby-Specific Advantages

1. **Readability**: Clean, natural syntax
2. **Metaprogramming**: Flexible abstractions
3. **Gems**: Mature ecosystem (Rails, RSpec, Sidekiq)
4. **Blocks & Procs**: Natural dependency injection
5. **Modules**: Code reuse through mixins
6. **ActiveRecord**: ORM with good patterns
7. **Testing Culture**: RSpec and Minitest are powerful

## Common Pitfalls

### ❌ Fat Models

```ruby
# BAD
class Order < ApplicationRecord
  def calculate_total
    items.sum(&:price)
  end

  def apply_discount
    # ...
  end

  def process_payment
    # ...
  end
end

# GOOD
class Order < ApplicationRecord
  # Only persistence logic
end

class OrderService
  def create_order(user_id, items)
    # Orchestration logic
  end
end
```

### ❌ Controllers Calling ActiveRecord Directly

```ruby
# BAD
class OrdersController < ApplicationController
  def create
    @order = Order.create!(params[:order])  # ← Hard coupling
  end
end

# GOOD
class OrdersController < ApplicationController
  def create
    result = OrderService.new.create_order(params[:user_id], params[:items])
    render json: result
  end
end
```

### ❌ Tight Coupling to External Services

```ruby
# BAD
class OrderService
  def charge_payment(order)
    Stripe::Charge.create(amount: order.total)  # ← Hard dependency
  end
end

# GOOD
class OrderService
  def initialize(payment: StripePaymentService.new)
    @payment = payment
  end

  def charge_payment(order)
    @payment.charge(order.id, order.total)
  end
end
```

## See Also

- [Service Layer Guide](../../3-IMPLEMENT/SERVICE_LAYER_GUIDE.md)
- [Repository Pattern](../../3-IMPLEMENT/REPOSITORY_PATTERN.md)
- [Ports & Adapters](../../3-IMPLEMENT/PORTS_ADAPTERS_GUIDE.md)
