# Python Pragmatic Architecture Patterns

## Overview

This guide covers language-specific patterns for implementing the Pragmatic Architecture framework in Python, with a focus on FastAPI/Django applications. Python's strong typing support, dataclasses, and decorator patterns make it well-suited to clean architecture.

## Core Language Features

### Dataclasses for Domain Objects

Python dataclasses provide clean, type-safe domain models:

```python
from dataclasses import dataclass
from typing import List
from enum import Enum

class OrderStatus(str, Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"

@dataclass
class OrderItem:
    product_id: str
    price: float
    quantity: int

    def subtotal(self) -> float:
        return self.price * self.quantity

@dataclass
class Order:
    id: str
    user_id: str
    items: List[OrderItem]
    total: float
    status: OrderStatus

    def calculate_total(self) -> float:
        return sum(item.subtotal() for item in self.items)

    def apply_discount(self, percent: float) -> float:
        if not 0 <= percent <= 100:
            raise ValueError("Discount must be between 0 and 100")
        return self.total * (1 - percent / 100)

    def eligible_for_free_shipping(self) -> bool:
        return self.calculate_total() > 100
```

### Type Hints for Clarity

Type hints improve readability and enable better tooling:

```python
from typing import Optional, Dict, Union
from abc import ABC, abstractmethod

class OrderService:
    def create_order(
        self,
        user_id: str,
        items: List[Dict[str, float]],
    ) -> Union[Dict[str, Order], Dict[str, str]]:
        """Create an order or return an error."""
        pass

    def apply_discount(
        self,
        order: Order,
        discount_percent: float,
    ) -> Optional[float]:
        """Apply discount and return new total, or None if invalid."""
        try:
            return order.apply_discount(discount_percent)
        except ValueError:
            return None
```

## Pattern Structure

### Domain Module

Domain modules contain pure business logic:

```python
from dataclasses import dataclass
from typing import List
from enum import Enum

class OrderStatus(str, Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"

@dataclass
class OrderItem:
    product_id: str
    price: float
    quantity: int

    @property
    def subtotal(self) -> float:
        return self.price * self.quantity

@dataclass
class Order:
    id: str
    user_id: str
    items: List[OrderItem]
    total: float
    status: OrderStatus = OrderStatus.PENDING

    def calculate_total(self) -> float:
        """Sum all item subtotals (pure function)."""
        return sum(item.subtotal for item in self.items)

    def apply_discount(self, percent: float) -> float:
        """Apply percentage discount and return new total."""
        if not 0 <= percent <= 100:
            raise ValueError("Discount must be 0-100%")
        return self.total * (1 - percent / 100)

    def is_valid(self) -> bool:
        """Check if order is in valid state."""
        return self.total > 0 and len(self.items) > 0

    @staticmethod
    def from_dict(data: dict) -> "Order":
        """Factory method to create from dictionary."""
        items = [OrderItem(**item) for item in data.get("items", [])]
        return Order(
            id=data["id"],
            user_id=data["user_id"],
            items=items,
            total=data.get("total", 0),
        )
```

### Service Layer

Services orchestrate domain logic and manage dependencies:

```python
from typing import Optional, Dict, Union, Callable
from dataclasses import dataclass

class OrderError(Exception):
    """Base exception for order service."""
    pass

class UserNotFoundError(OrderError):
    """User could not be found."""
    pass

class PaymentFailedError(OrderError):
    """Payment processing failed."""
    pass

class OrderService:
    def __init__(
        self,
        user_repo: "UserRepository",
        order_repo: "OrderRepository",
        payment_adapter: "PaymentPort",
    ):
        self.user_repo = user_repo
        self.order_repo = order_repo
        self.payment_adapter = payment_adapter

    def create_order(
        self,
        user_id: str,
        items: List[Dict[str, float]],
    ) -> Union[Dict[str, Order], Dict[str, str]]:
        """Create a new order with payment processing."""
        try:
            # Fetch user
            user = self.user_repo.get(user_id)
            if not user:
                raise UserNotFoundError(f"User {user_id} not found")

            # Build order
            order_items = [OrderItem(**item) for item in items]
            order = Order(
                id=str(uuid.uuid4()),
                user_id=user_id,
                items=order_items,
                total=sum(item.subtotal for item in order_items),
            )

            # Validate order
            if not order.is_valid():
                return {"error": "Invalid order"}

            # Process payment
            charge = self.payment_adapter.charge(
                user.payment_method_id,
                order.total,
            )
            if not charge:
                raise PaymentFailedError("Payment was declined")

            # Save order
            saved_order = self.order_repo.insert(order)
            return {"data": saved_order}

        except UserNotFoundError as e:
            return {"error": str(e)}
        except PaymentFailedError as e:
            return {"error": str(e)}
        except Exception as e:
            return {"error": "Internal server error"}

    def apply_discount_code(
        self,
        order_id: str,
        code: str,
    ) -> Union[Dict[str, Order], Dict[str, str]]:
        """Apply a discount code to an order."""
        try:
            order = self.order_repo.get(order_id)
            if not order:
                return {"error": "Order not found"}

            discount = DiscountService.validate_code(code)
            if not discount:
                return {"error": "Invalid discount code"}

            new_total = order.apply_discount(discount["percent"])
            updated_order = Order(
                id=order.id,
                user_id=order.user_id,
                items=order.items,
                total=new_total,
                status=order.status,
            )

            saved = self.order_repo.update(updated_order)
            return {"data": saved}

        except Exception as e:
            return {"error": "Internal server error"}
```

### Repository Pattern

Repositories abstract data access:

```python
from abc import ABC, abstractmethod
from typing import Optional, List

class OrderRepository(ABC):
    """Abstract repository for orders."""

    @abstractmethod
    def get(self, order_id: str) -> Optional[Order]:
        """Fetch order by ID."""
        pass

    @abstractmethod
    def insert(self, order: Order) -> Order:
        """Insert a new order."""
        pass

    @abstractmethod
    def update(self, order: Order) -> Order:
        """Update an existing order."""
        pass

    @abstractmethod
    def list_by_user(self, user_id: str) -> List[Order]:
        """List all orders for a user."""
        pass

class SQLAlchemyOrderRepository(OrderRepository):
    """SQLAlchemy implementation of OrderRepository."""

    def __init__(self, session):
        self.session = session

    def get(self, order_id: str) -> Optional[Order]:
        """Fetch order by ID from database."""
        schema = self.session.query(OrderSchema).filter_by(id=order_id).first()
        if not schema:
            return None
        return self._schema_to_domain(schema)

    def insert(self, order: Order) -> Order:
        """Insert order into database."""
        schema = OrderSchema(
            id=order.id,
            user_id=order.user_id,
            items=order.items,
            total=order.total,
            status=order.status.value,
        )
        self.session.add(schema)
        self.session.commit()
        return self._schema_to_domain(schema)

    def update(self, order: Order) -> Order:
        """Update order in database."""
        schema = self.session.query(OrderSchema).filter_by(id=order.id).first()
        if not schema:
            raise ValueError(f"Order {order.id} not found")

        schema.total = order.total
        schema.status = order.status.value
        self.session.commit()
        return self._schema_to_domain(schema)

    def list_by_user(self, user_id: str) -> List[Order]:
        """List all orders for user."""
        schemas = self.session.query(OrderSchema).filter_by(user_id=user_id).all()
        return [self._schema_to_domain(s) for s in schemas]

    def _schema_to_domain(self, schema: "OrderSchema") -> Order:
        """Convert database schema to domain object."""
        return Order(
            id=schema.id,
            user_id=schema.user_id,
            items=schema.items,
            total=schema.total,
            status=OrderStatus(schema.status),
        )
```

### Port Interface

Ports define contracts for adapters:

```python
from abc import ABC, abstractmethod
from typing import Dict, Optional

class PaymentPort(ABC):
    """Port for payment processing."""

    @abstractmethod
    def charge(self, payment_method_id: str, amount: float) -> Optional[Dict]:
        """Charge a payment method."""
        pass

    @abstractmethod
    def refund(self, charge_id: str, amount: float) -> Optional[Dict]:
        """Refund a charge."""
        pass
```

### Adapter Pattern

Adapters implement ports for external services:

```python
from typing import Optional, Dict
import stripe

class StripePaymentAdapter(PaymentPort):
    """Stripe payment adapter."""

    def __init__(self, api_key: str):
        stripe.api_key = api_key

    def charge(self, payment_method_id: str, amount: float) -> Optional[Dict]:
        """Create a charge with Stripe."""
        try:
            charge = stripe.Charge.create(
                amount=int(amount * 100),  # Convert to cents
                currency="usd",
                source=payment_method_id,
            )
            return {
                "id": charge.id,
                "amount": charge.amount / 100,
                "status": charge.status,
            }
        except stripe.error.CardError as e:
            return None

    def refund(self, charge_id: str, amount: float) -> Optional[Dict]:
        """Refund a charge."""
        try:
            refund = stripe.Refund.create(
                charge=charge_id,
                amount=int(amount * 100),
            )
            return {
                "id": refund.id,
                "amount": refund.amount / 100,
            }
        except stripe.error.InvalidRequestError:
            return None

class MockPaymentAdapter(PaymentPort):
    """Mock payment adapter for testing."""

    def charge(self, payment_method_id: str, amount: float) -> Optional[Dict]:
        """Mock charge."""
        return {
            "id": f"mock-{uuid.uuid4()}",
            "amount": amount,
            "status": "succeeded",
        }

    def refund(self, charge_id: str, amount: float) -> Optional[Dict]:
        """Mock refund."""
        return {
            "id": f"mock-refund-{charge_id}",
            "amount": amount,
        }
```

## Testing Strategy

### Unit Tests (Domain)

Test pure domain logic with no dependencies:

```python
import pytest
from orders.domain import Order, OrderItem, OrderStatus

class TestOrder:
    def test_calculate_total(self):
        items = [
            OrderItem(product_id="1", price=10.0, quantity=2),
            OrderItem(product_id="2", price=5.0, quantity=1),
        ]
        order = Order(
            id="1",
            user_id="1",
            items=items,
            total=0,
        )
        assert order.calculate_total() == 25.0

    def test_apply_discount(self):
        order = Order(
            id="1",
            user_id="1",
            items=[],
            total=100.0,
        )
        result = order.apply_discount(10)
        assert result == 90.0

    def test_apply_discount_invalid(self):
        order = Order(
            id="1",
            user_id="1",
            items=[],
            total=100.0,
        )
        with pytest.raises(ValueError):
            order.apply_discount(-10)

    def test_eligible_for_free_shipping(self):
        order = Order(
            id="1",
            user_id="1",
            items=[],
            total=150.0,
        )
        assert order.eligible_for_free_shipping() is True
```

### Integration Tests (Service)

Mock dependencies and test orchestration:

```python
import pytest
from orders.service import OrderService
from orders.domain import Order, OrderItem

class MockUserRepository:
    def get(self, user_id: str):
        if user_id == "nonexistent":
            return None
        return {"id": user_id, "payment_method_id": "pm_test"}

class MockOrderRepository:
    def insert(self, order: Order) -> Order:
        return order

class MockPaymentAdapter:
    def charge(self, payment_method_id: str, amount: float):
        return {"id": "charge-1", "amount": amount}

class TestOrderService:
    @pytest.fixture
    def service(self):
        return OrderService(
            user_repo=MockUserRepository(),
            order_repo=MockOrderRepository(),
            payment_adapter=MockPaymentAdapter(),
        )

    def test_create_order_success(self, service):
        items = [{"product_id": "1", "price": 10.0, "quantity": 1}]
        result = service.create_order("user-1", items)

        assert "data" in result
        assert result["data"].total == 10.0

    def test_create_order_user_not_found(self, service):
        items = [{"product_id": "1", "price": 10.0, "quantity": 1}]
        result = service.create_order("nonexistent", items)

        assert "error" in result
        assert "not found" in result["error"]
```

## Dependency Injection

### Constructor Injection

Inject dependencies through the constructor:

```python
class OrderService:
    def __init__(
        self,
        user_repo: UserRepository,
        order_repo: OrderRepository,
        payment_adapter: PaymentPort,
    ):
        self.user_repo = user_repo
        self.order_repo = order_repo
        self.payment_adapter = payment_adapter

# In production
service = OrderService(
    user_repo=SQLAlchemyUserRepository(session),
    order_repo=SQLAlchemyOrderRepository(session),
    payment_adapter=StripePaymentAdapter(api_key),
)

# In tests
service = OrderService(
    user_repo=MockUserRepository(),
    order_repo=MockOrderRepository(),
    payment_adapter=MockPaymentAdapter(),
)
```

### Dependency Container

Use a container for complex dependency graphs:

```python
from dataclasses import dataclass
from typing import Any, Dict, Callable

class Container:
    def __init__(self):
        self._services: Dict[str, Callable] = {}

    def register(self, name: str, factory: Callable) -> None:
        """Register a service factory."""
        self._services[name] = factory

    def resolve(self, name: str) -> Any:
        """Resolve a service."""
        if name not in self._services:
            raise ValueError(f"Service {name} not registered")
        return self._services[name]()

# Setup
container = Container()
container.register("user_repo", lambda: SQLAlchemyUserRepository(session))
container.register("order_repo", lambda: SQLAlchemyOrderRepository(session))
container.register("payment_adapter", lambda: StripePaymentAdapter(api_key))
container.register(
    "order_service",
    lambda: OrderService(
        user_repo=container.resolve("user_repo"),
        order_repo=container.resolve("order_repo"),
        payment_adapter=container.resolve("payment_adapter"),
    ),
)

# Usage
service = container.resolve("order_service")
```

## FastAPI Integration

### Organizing FastAPI Apps

Keep endpoints thin by delegating to services:

```python
from fastapi import FastAPI, HTTPException
from typing import List

app = FastAPI()

# Dependency injection
def get_order_service() -> OrderService:
    return OrderService(
        user_repo=SQLAlchemyUserRepository(session),
        order_repo=SQLAlchemyOrderRepository(session),
        payment_adapter=StripePaymentAdapter(api_key),
    )

@app.post("/orders")
async def create_order(
    user_id: str,
    items: List[Dict],
    service: OrderService = Depends(get_order_service),
):
    """Create a new order."""
    result = service.create_order(user_id, items)

    if "error" in result:
        raise HTTPException(status_code=400, detail=result["error"])

    return result["data"]

@app.post("/orders/{order_id}/discount")
async def apply_discount(
    order_id: str,
    code: str,
    service: OrderService = Depends(get_order_service),
):
    """Apply a discount code to an order."""
    result = service.apply_discount_code(order_id, code)

    if "error" in result:
        raise HTTPException(status_code=400, detail=result["error"])

    return result["data"]
```

## Django Integration

### Organizing Django Apps

Keep views and models separate from business logic:

```python
# orders/services.py
class OrderService:
    def create_order(self, user_id: str, items: List[Dict]):
        # Business logic
        pass

# orders/views.py
from django.http import JsonResponse

def create_order(request):
    """API endpoint for creating orders."""
    data = json.loads(request.body)
    service = OrderService()
    result = service.create_order(data["user_id"], data["items"])

    if "error" in result:
        return JsonResponse({"error": result["error"]}, status=400)

    return JsonResponse({"data": result["data"]})

# orders/models.py
from django.db import models

class OrderModel(models.Model):
    """ORM model - separate from domain Order."""
    id = models.CharField(max_length=36, primary_key=True)
    user_id = models.CharField(max_length=36)
    total = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20)

    class Meta:
        db_table = "orders"
```

## Python-Specific Advantages

1. **Type Hints**: Static type checking with mypy
2. **Dataclasses**: Clean, lightweight domain models
3. **ABC**: Enforce interface contracts
4. **Decorators**: Clean dependency injection
5. **Context Managers**: Resource management
6. **FastAPI**: Modern async web framework
7. **SQLAlchemy**: Powerful, flexible ORM

## Common Pitfalls

### ❌ Mixing Domain and Database Models

```python
# BAD
from django.db import models

class Order(models.Model):  # ← Domain logic in ORM model
    total = models.DecimalField()

    def calculate_total(self):
        return sum(self.items.all())

# GOOD
@dataclass
class Order:  # ← Pure domain
    total: float

class OrderModel(models.Model):  # ← Separate ORM model
    total = models.DecimalField()
```

### ❌ Service Methods With Direct Database Access

```python
# BAD
class OrderService:
    def create_order(self, user_id, items):
        from django.db import connection
        connection.execute(...)  # ← Hard coupling to database

# GOOD
class OrderService:
    def __init__(self, repo: OrderRepository):
        self.repo = repo

    def create_order(self, user_id, items):
        self.repo.insert(order)  # ← Dependency injected
```

### ❌ Tight Coupling to External APIs

```python
# BAD
class OrderService:
    def charge(self, order):
        import stripe
        stripe.Charge.create(...)  # ← Hard dependency on Stripe

# GOOD
class OrderService:
    def __init__(self, payment: PaymentPort):
        self.payment = payment

    def charge(self, order):
        self.payment.charge(...)  # ← Adapter pattern
```

## See Also

- [Service Layer Guide](../../3-IMPLEMENT/SERVICE_LAYER_GUIDE.md)
- [Repository Pattern](../../3-IMPLEMENT/REPOSITORY_PATTERN.md)
- [Ports & Adapters](../../3-IMPLEMENT/PORTS_ADAPTERS_GUIDE.md)
