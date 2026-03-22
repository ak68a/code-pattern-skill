# Singleton

**Category:** Creational
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/singleton)

## Intent

Singleton is a creational design pattern that lets you ensure that a class has only one instance, while providing a global access point to this instance.

## Problem

The Singleton pattern solves two problems simultaneously (violating Single Responsibility Principle):

1. **Ensure a class has just a single instance.** The most common reason is to control access to a shared resource like a database or file. Constructors always return new objects by design, so this behavior requires a special mechanism.

2. **Provide a global access point to that instance.** Like global variables but safer -- protects the instance from being overwritten by other code. Consolidates the access logic in one class.

## Solution

All Singleton implementations share two steps:

- Make the default constructor private to prevent other objects from using `new`.
- Create a static creation method that acts as a constructor. It calls the private constructor to create an object and saves it in a static field. All subsequent calls return the cached object.

## Real-World Analogy

A government is an excellent example. A country has only one official government. Regardless of who forms it, "The Government of X" is a global access point identifying the group in charge.

## Structure

1. **Singleton** -- declares the static `getInstance` method that returns the same instance of its own class. The constructor is hidden from client code. `getInstance` is the only way to get the Singleton object.

## Pseudocode

```
class Database is
    private static field instance: Database

    private constructor Database() is
        // Initialization code, e.g., actual database connection.

    public static method getInstance() is
        if (Database.instance == null) then
            acquireThreadLock() and then
                // Double-check: ensure another thread hasn't
                // initialized while waiting for the lock.
                if (Database.instance == null) then
                    Database.instance = new Database()
        return Database.instance

    public method query(sql) is
        // All database queries go through this method.
        // Can add throttling or caching logic here.

class Application is
    method main() is
        Database foo = Database.getInstance()
        foo.query("SELECT ...")
        Database bar = Database.getInstance()
        bar.query("SELECT ...")
        // foo and bar contain the same object.
```

## Applicability

**Use when a class should have just a single instance available to all clients** -- for example, a single database object shared by different parts of the program. The pattern disables all other means of creating objects except the special creation method.

**Use for stricter control over global variables.** The pattern guarantees just one instance. Nothing except the Singleton class itself can replace the cached instance. You can adjust this to allow any number of instances by changing only the `getInstance` body.

## How to Implement

1. Add a private static field to the class for storing the singleton instance.
2. Declare a public static creation method for getting the singleton instance.
3. Implement "lazy initialization" inside the static method -- create a new object on the first call and store it in the static field. Return that instance on all subsequent calls.
4. Make the constructor private. The static method can still call it, but nothing else can.
5. Replace all direct calls to the constructor with calls to the static creation method.

## Pros and Cons

### Pros
- Guaranteed single instance of a class.
- Global access point to that instance.
- Lazy initialization -- object created only when first requested.

### Cons
- Violates Single Responsibility Principle (solves two problems at once).
- Can mask bad design when components know too much about each other.
- Requires special treatment in multithreaded environments to prevent multiple instances.
- Difficult to unit test -- test frameworks rely on inheritance for mocking, but the constructor is private and static methods can't be overridden in most languages.

## Relations with Other Patterns

- A Facade can often be transformed into a Singleton since a single facade object is sufficient in most cases.
- Flyweight resembles Singleton if you reduced all shared states to just one flyweight object. Key differences: (1) there should be only one Singleton instance vs. multiple Flyweight instances with different intrinsic states; (2) Singleton objects can be mutable while Flyweight objects are immutable.
- Abstract Factories, Builders, and Prototypes can all be implemented as Singletons.
