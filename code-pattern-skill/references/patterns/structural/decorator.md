# Decorator

**Also known as:** Wrapper
**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/decorator)

## Intent

Decorator is a structural design pattern that lets you attach new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

## Problem

Consider a notification library with a `Notifier` class that sends emails. Users want SMS, Facebook, and Slack notifications too. Creating subclasses for each type works initially, but combining multiple notification types (email + SMS + Slack) leads to combinatorial explosion of subclasses. Each new combination multiplies the number of classes needed.

## Solution

Instead of inheritance, use composition. A "wrapper" object can be linked with a target object. The wrapper contains the same set of methods as the target and delegates all requests to it, but may alter the result by doing something before or after passing the request.

The wrapper implements the same interface as the wrapped object -- from the client's perspective they're identical. The wrapper's reference field accepts any object following that interface, letting you cover an object in multiple wrappers and add combined behavior.

In the notification example, leave simple email behavior in the base `Notifier` class and turn other notification methods into decorators. The client wraps a base notifier in a set of decorators matching their preferences. The resulting objects form a stack. The last decorator in the stack is what the client works with.

## Real-World Analogy

Wearing clothes: when cold, wrap yourself in a sweater. Still cold? Add a jacket on top. Raining? Put on a raincoat. All garments extend your basic behavior but aren't part of you, and you can easily remove any piece.

## Structure

1. **Component** -- common interface for both wrappers and wrapped objects.
2. **Concrete Component** -- class of objects being wrapped. Defines basic behavior that decorators can alter.
3. **Base Decorator** -- has a field for referencing a wrapped object (declared as the component interface type). Delegates all operations to the wrapped object.
4. **Concrete Decorators** -- define extra behaviors added to components dynamically. Override methods of the base decorator and execute their behavior before or after calling the parent method.
5. **Client** -- can wrap components in multiple layers of decorators, working with all objects via the component interface.

## Pseudocode

```
interface DataSource is
    method writeData(data)
    method readData():data

class FileDataSource implements DataSource is
    constructor FileDataSource(filename) { ... }
    method writeData(data) is
        // Write data to file.
    method readData():data is
        // Read data from file.

class DataSourceDecorator implements DataSource is
    protected field wrappee: DataSource
    constructor DataSourceDecorator(source: DataSource) is
        wrappee = source
    method writeData(data) is
        wrappee.writeData(data)
    method readData():data is
        return wrappee.readData()

class EncryptionDecorator extends DataSourceDecorator is
    method writeData(data) is
        // 1. Encrypt passed data.
        // 2. Pass encrypted data to wrappee's writeData.
    method readData():data is
        // 1. Get data from wrappee's readData.
        // 2. Decrypt it if encrypted.
        // 3. Return result.

class CompressionDecorator extends DataSourceDecorator is
    method writeData(data) is
        // 1. Compress passed data.
        // 2. Pass compressed data to wrappee's writeData.
    method readData():data is
        // 1. Get data from wrappee's readData.
        // 2. Decompress it if compressed.
        // 3. Return result.

class Application is
    method dumbUsageExample() is
        source = new FileDataSource("somefile.dat")
        source.writeData(salaryRecords)
        // Plain data written.

        source = new CompressionDecorator(source)
        source.writeData(salaryRecords)
        // Compressed data written.

        source = new EncryptionDecorator(source)
        // Stack: Encryption > Compression > FileDataSource
        source.writeData(salaryRecords)
        // Compressed and encrypted data written.

class SalaryManager is
    field source: DataSource
    constructor SalaryManager(source: DataSource) { ... }
    method load() is
        return source.readData()
    method save() is
        source.writeData(salaryRecords)

class ApplicationConfigurator is
    method configurationExample() is
        source = new FileDataSource("salary.dat")
        if (enabledEncryption)
            source = new EncryptionDecorator(source)
        if (enabledCompression)
            source = new CompressionDecorator(source)
        logger = new SalaryManager(source)
        salary = logger.load()
```

## Applicability

**Use when you need to assign extra behaviors to objects at runtime without breaking existing code.** Structure business logic into layers, create a decorator for each layer, and compose objects with various combinations of logic at runtime.

**Use when it's awkward or impossible to extend behavior using inheritance.** Many languages have `final` that prevents further extension. The only way to reuse existing behavior from a final class is to wrap it using the Decorator pattern.

## How to Implement

1. Ensure your business domain can be represented as a primary component with multiple optional layers over it.
2. Figure out methods common to both the primary component and optional layers. Create a component interface and declare those methods.
3. Create a concrete component class defining base behavior.
4. Create a base decorator class with a field for storing a reference to a wrapped object (declared with the component interface type).
5. Make sure all classes implement the component interface.
6. Create concrete decorators by extending the base decorator. Execute behavior before or after calling the parent method (which delegates to the wrapped object).
7. Client code is responsible for creating decorators and composing them.

## Pros and Cons

### Pros
- Extend behavior without making new subclasses.
- Add or remove responsibilities at runtime.
- Combine multiple behaviors by wrapping in multiple decorators.
- Single Responsibility Principle -- divide a monolithic class into several smaller classes.

### Cons
- Hard to remove a specific wrapper from the middle of a stack.
- Hard to implement decorators whose behavior doesn't depend on stack order.
- Initial configuration code of layers can look ugly.

## Relations with Other Patterns

- Adapter provides a different interface; Decorator keeps the same or extended interface. Decorator supports recursive composition; Adapter doesn't.
- Adapter accesses via different interface; Proxy keeps same interface; Decorator uses enhanced interface.
- Chain of Responsibility and Decorator have similar class structures (recursive composition). CoR handlers execute independently and can stop the chain; Decorators extend behavior while keeping the base interface consistent and can't break the flow.
- Composite and Decorator have similar structure diagrams. Decorator wraps only one child and adds responsibilities; Composite sums up children's results. They can cooperate.
- Designs heavy on Composite and Decorator benefit from Prototype (cloning complex structures).
- Decorator changes the skin of an object; Strategy changes the guts.
- Decorator and Proxy have similar structures but very different intents. Proxy manages the service object's lifecycle; composition of Decorators is controlled by the client.
