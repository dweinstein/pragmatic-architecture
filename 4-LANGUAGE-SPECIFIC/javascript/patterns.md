# JavaScript Pragmatic Architecture Patterns

## Overview

This guide covers language-specific patterns for implementing the Pragmatic Architecture framework in JavaScript/TypeScript, with a focus on Node.js and modern frameworks (Express, NestJS). TypeScript's type system and JavaScript's flexibility make it well-suited to clean architecture.

## Core Language Features

### Classes for Domain Objects

JavaScript classes provide clear domain modeling:

```javascript
class Order {
  constructor(id, userId, items, total, status = 'pending') {
    this.id = id;
    this.userId = userId;
    this.items = items;
    this.total = total;
    this.status = status;
  }

  calculateTotal() {
    return this.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }

  applyDiscount(percent) {
    if (percent < 0 || percent > 100) {
      throw new Error('Discount must be 0-100%');
    }
    return this.total * (1 - percent / 100);
  }

  isEligibleForFreeShipping() {
    return this.calculateTotal() > 100;
  }
}

module.exports = Order;
```

### TypeScript for Type Safety

TypeScript provides compile-time type checking:

```typescript
interface OrderItem {
  productId: string;
  price: number;
  quantity: number;
}

enum OrderStatus {
  PENDING = 'pending',
  PROCESSING = 'processing',
  COMPLETED = 'completed',
  FAILED = 'failed',
}

class Order {
  constructor(
    public id: string,
    public userId: string,
    public items: OrderItem[],
    public total: number,
    public status: OrderStatus = OrderStatus.PENDING,
  ) {}

  calculateTotal(): number {
    return this.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }

  applyDiscount(percent: number): number {
    if (percent < 0 || percent > 100) {
      throw new Error('Discount must be 0-100%');
    }
    return this.total * (1 - percent / 100);
  }

  isEligibleForFreeShipping(): boolean {
    return this.calculateTotal() > 100;
  }
}

export { Order, OrderItem, OrderStatus };
```

## Pattern Structure

### Domain Module

Domain modules contain pure business logic:

```typescript
// domain/Order.ts
export enum OrderStatus {
  PENDING = 'pending',
  PROCESSING = 'processing',
  COMPLETED = 'completed',
  FAILED = 'failed',
}

export interface OrderItem {
  productId: string;
  price: number;
  quantity: number;
}

export interface OrderProps {
  id: string;
  userId: string;
  items: OrderItem[];
  total: number;
  status: OrderStatus;
}

export class Order {
  constructor(
    readonly id: string,
    readonly userId: string,
    readonly items: OrderItem[],
    readonly total: number,
    readonly status: OrderStatus = OrderStatus.PENDING,
  ) {}

  // Pure functions - no side effects
  calculateTotal(): number {
    return this.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }

  applyDiscount(percent: number): number {
    if (percent < 0 || percent > 100) {
      throw new Error('Discount percent must be 0-100');
    }
    return this.total * (1 - percent / 100);
  }

  isValid(): boolean {
    return this.total > 0 && this.items.length > 0;
  }

  isEligibleForFreeShipping(): boolean {
    return this.calculateTotal() > 100;
  }

  static create(userId: string, items: OrderItem[]): Order {
    const total = items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    return new Order(
      Math.random().toString(36).substr(2, 9),
      userId,
      items,
      total,
      OrderStatus.PENDING,
    );
  }
}
```

### Service Layer

Services orchestrate domain logic and manage dependencies:

```typescript
// services/OrderService.ts
import { Order, OrderItem } from '../domain/Order';
import { UserRepository } from '../repositories/UserRepository';
import { OrderRepository } from '../repositories/OrderRepository';
import { PaymentPort } from '../ports/PaymentPort';

export class OrderServiceError extends Error {
  constructor(public code: string, message: string) {
    super(message);
  }
}

export class OrderService {
  constructor(
    private userRepo: UserRepository,
    private orderRepo: OrderRepository,
    private paymentAdapter: PaymentPort,
  ) {}

  async createOrder(
    userId: string,
    items: OrderItem[],
  ): Promise<{ ok: true; data: Order } | { ok: false; error: string }> {
    try {
      // Fetch user
      const user = await this.userRepo.get(userId);
      if (!user) {
        return { ok: false, error: `User ${userId} not found` };
      }

      // Create domain order
      const order = Order.create(userId, items);

      // Validate order
      if (!order.isValid()) {
        return { ok: false, error: 'Invalid order' };
      }

      // Process payment
      const charge = await this.paymentAdapter.charge(
        user.paymentMethodId,
        order.total,
      );

      if (!charge) {
        return { ok: false, error: 'Payment declined' };
      }

      // Save order
      const savedOrder = await this.orderRepo.insert(order);
      return { ok: true, data: savedOrder };
    } catch (error) {
      console.error('Error creating order:', error);
      return { ok: false, error: 'Internal server error' };
    }
  }

  async applyDiscountCode(
    orderId: string,
    code: string,
  ): Promise<{ ok: true; data: Order } | { ok: false; error: string }> {
    try {
      const order = await this.orderRepo.get(orderId);
      if (!order) {
        return { ok: false, error: 'Order not found' };
      }

      const discount = await DiscountService.validateCode(code);
      if (!discount) {
        return { ok: false, error: 'Invalid discount code' };
      }

      const newTotal = order.applyDiscount(discount.percent);
      const updated = await this.orderRepo.update({
        ...order,
        total: newTotal,
      });

      return { ok: true, data: updated };
    } catch (error) {
      console.error('Error applying discount:', error);
      return { ok: false, error: 'Internal server error' };
    }
  }
}
```

### Repository Pattern

Repositories abstract data access:

```typescript
// repositories/OrderRepository.ts
import { Order, OrderProps } from '../domain/Order';

export interface IOrderRepository {
  get(id: string): Promise<Order | null>;
  insert(order: Order): Promise<Order>;
  update(order: Order): Promise<Order>;
  listByUser(userId: string): Promise<Order[]>;
}

export class OrderRepository implements IOrderRepository {
  constructor(private db: any) {} // Database connection

  async get(id: string): Promise<Order | null> {
    const record = await this.db.query(
      'SELECT * FROM orders WHERE id = ?',
      [id],
    );

    if (!record) return null;
    return this.schemaToDomain(record);
  }

  async insert(order: Order): Promise<Order> {
    const result = await this.db.query(
      'INSERT INTO orders (id, user_id, items, total, status) VALUES (?, ?, ?, ?, ?)',
      [order.id, order.userId, JSON.stringify(order.items), order.total, order.status],
    );

    return order;
  }

  async update(order: Order): Promise<Order> {
    await this.db.query(
      'UPDATE orders SET total = ?, status = ? WHERE id = ?',
      [order.total, order.status, order.id],
    );

    return order;
  }

  async listByUser(userId: string): Promise<Order[]> {
    const records = await this.db.query(
      'SELECT * FROM orders WHERE user_id = ?',
      [userId],
    );

    return records.map((r: any) => this.schemaToDomain(r));
  }

  private schemaToDomain(schema: any): Order {
    return new Order(
      schema.id,
      schema.user_id,
      JSON.parse(schema.items),
      schema.total,
      schema.status,
    );
  }
}
```

### Port Interface

Ports define contracts for adapters:

```typescript
// ports/PaymentPort.ts
export interface ChargeResult {
  id: string;
  amount: number;
  status: string;
}

export interface PaymentPort {
  charge(paymentMethodId: string, amount: number): Promise<ChargeResult | null>;
  refund(chargeId: string, amount: number): Promise<ChargeResult | null>;
}
```

### Adapter Pattern

Adapters implement ports for external services:

```typescript
// adapters/StripePaymentAdapter.ts
import Stripe from 'stripe';
import { PaymentPort, ChargeResult } from '../ports/PaymentPort';

export class StripePaymentAdapter implements PaymentPort {
  private stripe: Stripe;

  constructor(apiKey: string) {
    this.stripe = new Stripe(apiKey);
  }

  async charge(paymentMethodId: string, amount: number): Promise<ChargeResult | null> {
    try {
      const charge = await this.stripe.charges.create({
        amount: Math.round(amount * 100), // Convert to cents
        currency: 'usd',
        source: paymentMethodId,
      });

      return {
        id: charge.id,
        amount: charge.amount / 100,
        status: charge.status,
      };
    } catch (error) {
      console.error('Stripe error:', error);
      return null;
    }
  }

  async refund(chargeId: string, amount: number): Promise<ChargeResult | null> {
    try {
      const refund = await this.stripe.refunds.create({
        charge: chargeId,
        amount: Math.round(amount * 100),
      });

      return {
        id: refund.id,
        amount: refund.amount / 100,
        status: refund.status,
      };
    } catch (error) {
      console.error('Stripe error:', error);
      return null;
    }
  }
}

// adapters/MockPaymentAdapter.ts
import { PaymentPort, ChargeResult } from '../ports/PaymentPort';

export class MockPaymentAdapter implements PaymentPort {
  async charge(paymentMethodId: string, amount: number): Promise<ChargeResult> {
    return {
      id: `mock-${Math.random().toString(36).substr(2, 9)}`,
      amount,
      status: 'succeeded',
    };
  }

  async refund(chargeId: string, amount: number): Promise<ChargeResult> {
    return {
      id: `mock-refund-${chargeId}`,
      amount,
      status: 'succeeded',
    };
  }
}
```

## Testing Strategy

### Unit Tests (Domain)

Test pure domain logic with no dependencies:

```typescript
// __tests__/domain/Order.test.ts
import { Order, OrderStatus } from '../../domain/Order';

describe('Order', () => {
  describe('calculateTotal', () => {
    it('sums item prices with quantities', () => {
      const order = new Order(
        '1',
        'user-1',
        [
          { productId: '1', price: 10, quantity: 2 },
          { productId: '2', price: 5, quantity: 1 },
        ],
        0,
      );

      expect(order.calculateTotal()).toBe(25);
    });
  });

  describe('applyDiscount', () => {
    it('applies percentage discount', () => {
      const order = new Order('1', 'user-1', [], 100, OrderStatus.PENDING);
      expect(order.applyDiscount(10)).toBe(90);
    });

    it('rejects invalid discount', () => {
      const order = new Order('1', 'user-1', [], 100, OrderStatus.PENDING);
      expect(() => order.applyDiscount(-10)).toThrow();
    });
  });

  describe('isEligibleForFreeShipping', () => {
    it('returns true for orders over $100', () => {
      const order = new Order('1', 'user-1', [], 150, OrderStatus.PENDING);
      expect(order.isEligibleForFreeShipping()).toBe(true);
    });
  });
});
```

### Integration Tests (Service)

Mock dependencies and test orchestration:

```typescript
// __tests__/services/OrderService.test.ts
import { OrderService } from '../../services/OrderService';
import { MockPaymentAdapter } from '../../adapters/MockPaymentAdapter';

class MockUserRepository {
  async get(id: string) {
    if (id === 'nonexistent') return null;
    return { id, paymentMethodId: 'pm_test', email: 'test@example.com' };
  }
}

class MockOrderRepository {
  async insert(order: any) {
    return order;
  }

  async get(id: string) {
    if (id === 'nonexistent') return null;
    return {
      id,
      userId: 'user-1',
      items: [],
      total: 50,
      status: 'pending',
    };
  }

  async update(order: any) {
    return order;
  }
}

describe('OrderService', () => {
  let service: OrderService;

  beforeEach(() => {
    service = new OrderService(
      new MockUserRepository() as any,
      new MockOrderRepository() as any,
      new MockPaymentAdapter(),
    );
  });

  it('creates order with valid user and items', async () => {
    const result = await service.createOrder('user-1', [
      { productId: '1', price: 10, quantity: 1 },
    ]);

    expect(result.ok).toBe(true);
    if (result.ok) {
      expect(result.data.total).toBe(10);
    }
  });

  it('returns error when user not found', async () => {
    const result = await service.createOrder('nonexistent', [
      { productId: '1', price: 10, quantity: 1 },
    ]);

    expect(result.ok).toBe(false);
    if (!result.ok) {
      expect(result.error).toContain('not found');
    }
  });
});
```

## Dependency Injection

### Constructor Injection

Inject dependencies through the constructor:

```typescript
// Production
const userRepo = new UserRepository(db);
const orderRepo = new OrderRepository(db);
const paymentAdapter = new StripePaymentAdapter(process.env.STRIPE_API_KEY);

const orderService = new OrderService(userRepo, orderRepo, paymentAdapter);

// Tests
const orderService = new OrderService(
  new MockUserRepository(),
  new MockOrderRepository(),
  new MockPaymentAdapter(),
);
```

### Dependency Container

Use a container for complex dependency graphs:

```typescript
// config/Container.ts
export class Container {
  private services: Map<string, () => any> = new Map();

  register(key: string, factory: () => any): void {
    this.services.set(key, factory);
  }

  resolve(key: string): any {
    const factory = this.services.get(key);
    if (!factory) {
      throw new Error(`Service ${key} not registered`);
    }
    return factory();
  }
}

// Setup
const container = new Container();

container.register('userRepo', () => new UserRepository(db));
container.register('orderRepo', () => new OrderRepository(db));
container.register('paymentAdapter', () => new StripePaymentAdapter(process.env.STRIPE_API_KEY));

container.register('orderService', () =>
  new OrderService(
    container.resolve('userRepo'),
    container.resolve('orderRepo'),
    container.resolve('paymentAdapter'),
  ),
);

// Usage
const service = container.resolve('orderService');
```

## Express Integration

### Organizing Express Apps

Keep routes thin by delegating to services:

```typescript
// routes/orders.ts
import { Router, Request, Response } from 'express';
import { Container } from '../config/Container';

const router = Router();
const container = new Container();

router.post('/orders', async (req: Request, res: Response) => {
  const service = container.resolve('orderService');
  const result = await service.createOrder(req.body.userId, req.body.items);

  if (!result.ok) {
    return res.status(400).json({ error: result.error });
  }

  res.json({ data: result.data });
});

router.post('/orders/:id/discount', async (req: Request, res: Response) => {
  const service = container.resolve('orderService');
  const result = await service.applyDiscountCode(req.params.id, req.body.code);

  if (!result.ok) {
    return res.status(400).json({ error: result.error });
  }

  res.json({ data: result.data });
});

export default router;
```

## NestJS Integration

### Organizing NestJS Apps

NestJS has built-in dependency injection:

```typescript
// orders/services/order.service.ts
import { Injectable } from '@nestjs/common';
import { Order } from '../domain/Order';
import { UserRepository } from '../repositories/user.repository';
import { OrderRepository } from '../repositories/order.repository';
import { PaymentPort } from '../ports/payment.port';

@Injectable()
export class OrderService {
  constructor(
    private userRepo: UserRepository,
    private orderRepo: OrderRepository,
    private paymentAdapter: PaymentPort,
  ) {}

  async createOrder(userId: string, items: any[]) {
    // ... business logic
  }
}

// orders/controllers/order.controller.ts
import { Controller, Post, Body } from '@nestjs/common';
import { OrderService } from '../services/order.service';

@Controller('orders')
export class OrderController {
  constructor(private orderService: OrderService) {}

  @Post()
  async create(@Body() dto: any) {
    const result = await this.orderService.createOrder(dto.userId, dto.items);

    if (!result.ok) {
      throw new BadRequestException(result.error);
    }

    return result.data;
  }
}

// orders/orders.module.ts
import { Module } from '@nestjs/common';
import { OrderService } from './services/order.service';
import { OrderController } from './controllers/order.controller';
import { UserRepository } from './repositories/user.repository';
import { OrderRepository } from './repositories/order.repository';

@Module({
  providers: [OrderService, UserRepository, OrderRepository],
  controllers: [OrderController],
})
export class OrdersModule {}
```

## JavaScript-Specific Advantages

1. **Single Language**: Share code between frontend and backend
2. **Async/Await**: Clean asynchronous programming
3. **TypeScript**: Optional static typing
4. **npm Ecosystem**: Vast library support
5. **Node.js Performance**: Fast, event-driven I/O
6. **Express/NestJS**: Lightweight to opinionated frameworks
7. **Testing**: Jest, Mocha, and other mature tools

## Common Pitfalls

### ❌ Mixing Business Logic in Routes

```javascript
// BAD
app.post('/orders', async (req, res) => {
  const order = await db.Order.create({...}); // ← Business logic in route
  const charge = await stripe.charges.create(...);
  res.json(order);
});

// GOOD
app.post('/orders', async (req, res) => {
  const result = await orderService.createOrder(...); // ← Service handles logic
  if (!result.ok) {
    return res.status(400).json({ error: result.error });
  }
  res.json(result.data);
});
```

### ❌ Hard Dependencies on External Services

```typescript
// BAD
export class OrderService {
  async createOrder(userId: string, items: any[]) {
    // ...
    const charge = await Stripe.charges.create(...); // ← Hard dependency
  }
}

// GOOD
export class OrderService {
  constructor(private paymentAdapter: PaymentPort) {}

  async createOrder(userId: string, items: any[]) {
    // ...
    const charge = await this.paymentAdapter.charge(...); // ← Injected dependency
  }
}
```

### ❌ Returning Database Models from Services

```typescript
// BAD
export class OrderService {
  async getOrder(id: string) {
    return await OrderModel.findById(id); // ← Returns database model
  }
}

// GOOD
export class OrderService {
  async getOrder(id: string) {
    const record = await this.repo.get(id);
    if (!record) return null;
    return toDomain(record); // ← Returns domain object
  }
}
```

## See Also

- [Service Layer Guide](../../3-IMPLEMENT/SERVICE_LAYER_GUIDE.md)
- [Repository Pattern](../../3-IMPLEMENT/REPOSITORY_PATTERN.md)
- [Ports & Adapters](../../3-IMPLEMENT/PORTS_ADAPTERS_GUIDE.md)
