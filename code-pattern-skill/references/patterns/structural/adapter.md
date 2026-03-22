# Adapter

**Also known as:** Wrapper
**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/adapter)

## Intent

Adapter is a structural design pattern that allows objects with incompatible interfaces to collaborate.

## Problem

Consider a stock market monitoring app that downloads data in XML format and displays charts. You want to integrate a third-party analytics library, but it only works with JSON. You could change the library, but that might break existing code or you might not have access to the source. You need a translation layer.

## Solution

Create an adapter -- a special object that converts the interface of one object so another can understand it. The adapter wraps one of the objects, hiding the conversion complexity. The wrapped object isn't even aware of the adapter.

How it works:
1. The adapter gets an interface compatible with one of the existing objects.
2. Using this interface, the existing object can safely call the adapter's methods.
3. Upon receiving a call, the adapter passes the request to the second object in the format and order it expects.

Two-way adapters that convert calls in both directions are also possible.

## Real-World Analogy

When traveling from the US to Europe, your US plug won't fit a German socket. A power plug adapter has the American-style socket and the European-style plug, bridging the incompatibility.

## Structure

### Object Adapter (Composition)
Uses object composition: the adapter implements the interface of one object and wraps the other. Works in all popular programming languages.

1. **Client** -- contains existing business logic.
2. **Client Interface** -- protocol other classes must follow to collaborate with client code.
3. **Service** -- some useful class (often third-party or legacy) with an incompatible interface.
4. **Adapter** -- implements the client interface while wrapping the service object. Translates calls from the client into calls the service understands.
5. Client code isn't coupled to the concrete adapter class as long as it works through the client interface.

### Class Adapter (Inheritance)
Uses multiple inheritance: the adapter inherits from both objects. Only possible in languages supporting multiple inheritance (e.g., C++).

1. **Class Adapter** -- inherits behaviors from both client and service. Adaptation happens in overridden methods. Can be used in place of an existing client class.

## Pseudocode

```
class RoundHole is
    constructor RoundHole(radius) { ... }
    method getRadius() is
        // Return the radius of the hole.
    method fits(peg: RoundPeg) is
        return this.getRadius() >= peg.getRadius()

class RoundPeg is
    constructor RoundPeg(radius) { ... }
    method getRadius() is
        // Return the radius of the peg.

class SquarePeg is
    constructor SquarePeg(width) { ... }
    method getWidth() is
        // Return the square peg width.

// Adapter translates the interface
class SquarePegAdapter extends RoundPeg is
    private field peg: SquarePeg
    constructor SquarePegAdapter(peg: SquarePeg) is
        this.peg = peg
    method getRadius() is
        return peg.getWidth() * Math.sqrt(2) / 2

// Client code
hole = new RoundHole(5)
rpeg = new RoundPeg(5)
hole.fits(rpeg) // true

small_sqpeg = new SquarePeg(5)
large_sqpeg = new SquarePeg(10)

small_sqpeg_adapter = new SquarePegAdapter(small_sqpeg)
large_sqpeg_adapter = new SquarePegAdapter(large_sqpeg)
hole.fits(small_sqpeg_adapter) // true
hole.fits(large_sqpeg_adapter) // false
```

## Applicability

**Use when you want to use an existing class but its interface isn't compatible with the rest of your code.** The Adapter creates a middle-layer class translating between your code and a legacy class, third-party class, or any class with a different interface.

**Use to reuse several existing subclasses that lack common functionality that can't be added to the superclass.** Instead of extending each subclass (duplicating code), put the missing functionality in an adapter class and wrap objects with missing features inside the adapter.

## How to Implement

1. Ensure you have at least two classes with incompatible interfaces: a useful service class and one or more client classes.
2. Declare the client interface describing how clients communicate with the service.
3. Create the adapter class following the client interface. Leave all methods empty initially.
4. Add a field to the adapter for storing a reference to the service object (typically initialized via constructor).
5. Implement all methods of the client interface in the adapter, delegating actual work to the service object and handling only interface/data format conversion.
6. Clients should use the adapter via the client interface, allowing you to change or extend adapters without affecting client code.

## Pros and Cons

### Pros
- Single Responsibility Principle -- interface/data conversion code is separated from primary business logic.
- Open/Closed Principle -- new adapters without breaking existing client code.

### Cons
- Overall code complexity increases. Sometimes it's simpler to just change the service class to match.

## Relations with Other Patterns

- Bridge is designed up-front for independent development; Adapter is used with existing apps to make incompatible classes work together.
- Adapter provides a completely different interface. Decorator keeps the same or extended interface. Decorator supports recursive composition; Adapter doesn't.
- Adapter accesses via different interface; Proxy keeps same interface; Decorator uses enhanced interface.
- Facade defines a new interface for existing objects; Adapter makes the existing interface usable. Adapter wraps one object; Facade works with an entire subsystem.
- Bridge, State, Strategy, and Adapter have very similar structures (composition/delegation) but solve different problems.
