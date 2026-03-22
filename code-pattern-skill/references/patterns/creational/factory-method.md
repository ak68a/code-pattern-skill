# Factory Method

**Also known as:** Virtual Constructor
**Category:** Creational
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/factory-method)

## Intent

Factory Method is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

## Problem

Consider a logistics management application. The first version only handles truck transport, so most code lives in a `Truck` class. When sea transport is needed, adding `Ship` requires touching the entire codebase because everything is coupled to `Truck`. Every future transport type means repeating this painful process. The result is code riddled with conditionals that switch behavior depending on the transport class.

## Solution

Replace direct object construction calls (`new ConcreteClass()`) with calls to a special factory method. Objects are still created via `new`, but from within the factory method. Subclasses override the factory method to change which product type is returned.

This works because all products share a common interface. For example, both `Truck` and `Ship` implement `Transport` with a `deliver()` method. `RoadLogistics.createTransport()` returns trucks; `SeaLogistics.createTransport()` returns ships. Client code treats everything as abstract `Transport`.

The creator class's primary responsibility is not creating products -- it typically contains core business logic related to products. The factory method decouples this logic from concrete product classes.

The factory method doesn't have to create new instances every time. It can return objects from a cache, object pool, or another source.

## Structure

1. **Product** -- declares the interface common to all objects the creator and its subclasses can produce.
2. **Concrete Products** -- different implementations of the product interface.
3. **Creator** -- declares the factory method that returns new product objects. The return type matches the product interface. Can be abstract (forcing subclasses to implement) or return a default product type.
4. **Concrete Creators** -- override the base factory method to return a different type of product.

## Pseudocode

```
// Creator class with factory method
class Dialog is
    abstract method createButton():Button

    method render() is
        Button okButton = createButton()
        okButton.onClick(closeDialog)
        okButton.render()

// Concrete creators
class WindowsDialog extends Dialog is
    method createButton():Button is
        return new WindowsButton()

class WebDialog extends Dialog is
    method createButton():Button is
        return new HTMLButton()

// Product interface
interface Button is
    method render()
    method onClick(f)

// Concrete products
class WindowsButton implements Button is
    method render(a, b) is
        // Render a button in Windows style.
    method onClick(f) is
        // Bind a native OS click event.

class HTMLButton implements Button is
    method render(a, b) is
        // Return an HTML representation of a button.
    method onClick(f) is
        // Bind a web browser click event.

// Application picks creator based on config
class Application is
    field dialog: Dialog

    method initialize() is
        config = readApplicationConfigFile()
        if (config.OS == "Windows") then
            dialog = new WindowsDialog()
        else if (config.OS == "Web") then
            dialog = new WebDialog()
        else
            throw new Exception("Error! Unknown operating system.")

    method main() is
        this.initialize()
        dialog.render()
```

## Applicability

**Use when you don't know the exact types and dependencies of objects your code should work with.** The factory method separates product construction from usage code, making it easy to extend product types independently. To add a new product type, create a new creator subclass and override the factory method.

**Use when you want to let users of your library or framework extend its internal components.** Users create a subclass of your framework class and override the factory method to produce their own custom components. For example, overriding `UIFramework.createButton()` to return custom `RoundButton` objects.

**Use when you want to save system resources by reusing existing objects instead of rebuilding them.** For resource-intensive objects (database connections, file systems, network resources), the factory method can check a pool of existing objects and return a free one, creating new objects only when needed.

## How to Implement

1. Make all products follow the same interface with methods that make sense in every product.
2. Add an empty factory method inside the creator class with a return type matching the common product interface.
3. Find all references to product constructors in the creator's code. Replace them one by one with calls to the factory method, extracting product creation code into the factory method.
4. Create a set of creator subclasses for each type of product listed in the factory method. Override the factory method in subclasses and extract the appropriate construction code from the base method.
5. If there are too many product types, you can reuse a control parameter from the base class in subclasses to select which product to create.
6. If the base factory method becomes empty after all extractions, make it abstract. If something remains, make it a default behavior.

## Pros and Cons

### Pros
- Avoids tight coupling between the creator and concrete products.
- Single Responsibility Principle -- product creation code in one place.
- Open/Closed Principle -- new products without breaking existing client code.

### Cons
- Code may become more complicated due to many new subclasses. Best case is introducing the pattern into an existing hierarchy of creator classes.

## Relations with Other Patterns

- Many designs start with Factory Method (simpler, customizable via subclasses) and evolve toward Abstract Factory, Prototype, or Builder (more flexible, more complex).
- Abstract Factory classes are often based on a set of Factory Methods, but you can also use Prototype to compose methods on these classes.
- Factory Method pairs well with Iterator to let collection subclasses return different types of compatible iterators.
- Prototype isn't based on inheritance (no drawbacks of inheritance) but requires complicated initialization of cloned objects. Factory Method is based on inheritance but doesn't require initialization.
- Factory Method is a specialization of Template Method. A Factory Method may also serve as a step in a larger Template Method.
