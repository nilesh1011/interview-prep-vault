# Design Patterns & Architecture

## 1. Singleton Pattern vs. DI Singleton Lifetime

### 30-Second Spoken Answer
> "In the Singleton design pattern, the class itself controls its single instance using a private constructor and a static reference, whereas in DI Singleton lifetime, the DI container manages creating and sharing a single instance across the application. DI Singleton is generally preferred in modern .NET because it promotes loose coupling and easier unit testing through constructor injection, while still requiring the service itself to be thread-safe and avoid capturing scoped dependencies."

### Key Differences
- **Singleton Pattern:** Class manages its own instance (`private` constructor + `static` instance); direct static calls can make unit testing/mocking harder.
- **DI Singleton (`AddSingleton`):** Container manages creation/lifetime (`IDisposable` cleanup) and injects dependencies cleanly via constructor.
- **Tricky Follow-up:** Injecting a `Scoped` service into a `Singleton` causes a **Captive Dependency** issue; `ValidateScopes` helps catch this, and shared mutable state needs thread safety.

---

## 2. Simple Factory vs. Factory Method vs. Abstract Factory

### 30-Second Spoken Answer
> "Simple Factory centralizes object creation in one helper class, usually with a switch or condition. Factory Method delegates creating a single type of product to subclasses so new product types can be added via subclassing. Abstract Factory goes a step further to create families of related, compatible objects together—such as an entire UI theme set—ensuring products from the same family match."

### Quick Memory Trick
- **Factory Method (F-M-S):** **F**actory **M**akes **S**ubclass objects (single product type, decided by subclass).
- **Abstract Factory:** **Related Family** of objects together (compatible set of objects).
