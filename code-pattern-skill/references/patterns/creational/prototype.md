# Prototype

**Also known as:** Clone
**Category:** Creational
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/prototype)

## Intent

Prototype is a creational design pattern that lets you copy existing objects without making your code dependent on their classes.

## Problem

To create an exact copy of an object, you'd create a new object of the same class and copy all field values. But some fields may be private and not visible from outside. Also, your code becomes dependent on that class -- sometimes you only know the interface, not the concrete class (e.g., a method parameter accepts any object following some interface).

## Solution

The Prototype pattern delegates cloning to the objects themselves. It declares a common interface (usually a single `clone` method) for all objects that support cloning. The `clone` method creates an object of the current class and copies all field values from the old object. Most languages let objects access private fields of other objects of the same class, so this works even for private fields.

An object that supports cloning is called a prototype. When objects have dozens of fields and hundreds of possible configurations, cloning serves as an alternative to subclassing. You create pre-configured prototypes and clone them instead of constructing new objects from scratch.

**Prototype Registry:** An optional registry stores frequently-used prototypes as a `name -> prototype` hash map for convenient access. Can also support more complex search criteria.

## Structure

### Basic Implementation
1. **Prototype** -- interface declaring the cloning methods (usually a single `clone` method).
2. **Concrete Prototype** -- implements cloning, handling edge cases like cloning linked objects, circular dependencies, etc.
3. **Client** -- produces a copy of any object following the prototype interface.

### Prototype Registry Implementation
1. **Prototype Registry** -- stores pre-built objects ready to be copied. Provides easy access to frequently-used prototypes via name lookup or complex search criteria.

## Pseudocode

```
abstract class Shape is
    field X: int
    field Y: int
    field color: string

    constructor Shape() is
        // ...

    // Prototype constructor -- initialized from existing object
    constructor Shape(source: Shape) is
        this()
        this.X = source.X
        this.Y = source.Y
        this.color = source.color

    abstract method clone():Shape

class Rectangle extends Shape is
    field width: int
    field height: int

    constructor Rectangle(source: Rectangle) is
        super(source)
        this.width = source.width
        this.height = source.height

    method clone():Shape is
        return new Rectangle(this)

class Circle extends Shape is
    field radius: int

    constructor Circle(source: Circle) is
        super(source)
        this.radius = source.radius

    method clone():Shape is
        return new Circle(this)

class Application is
    field shapes: array of Shape

    constructor Application() is
        Circle circle = new Circle()
        circle.X = 10
        circle.Y = 10
        circle.radius = 20
        shapes.add(circle)

        Circle anotherCircle = circle.clone()
        shapes.add(anotherCircle)
        // anotherCircle is an exact copy of circle

        Rectangle rectangle = new Rectangle()
        rectangle.width = 10
        rectangle.height = 20
        shapes.add(rectangle)

    method businessLogic() is
        Array shapesCopy = new Array of Shapes
        // Clone without knowing exact types -- polymorphism
        // ensures the right clone method is called
        foreach (s in shapes) do
            shapesCopy.add(s.clone())
```

## Applicability

**Use when code shouldn't depend on the concrete classes of objects being copied.** Common when working with objects from third-party code via some interface -- concrete classes are unknown.

**Use to reduce the number of subclasses that only differ in initialization.** Instead of creating subclasses for each common configuration, create pre-built prototypes and clone them.

## How to Implement

1. Create the prototype interface and declare the `clone` method in it (or add it to an existing class hierarchy).
2. Define an alternative constructor accepting an object of that class. Copy all field values from the passed object. For subclasses, call the parent constructor to handle cloning of parent's private fields.
3. The cloning method typically runs `new` with the prototypical constructor. Every class must explicitly override `clone` using its own class name.
4. Optionally, create a centralized prototype registry to store frequently-used prototypes. Can be a factory class, a static method on the base prototype class, or a separate registry.

## Pros and Cons

### Pros
- Clone objects without coupling to their concrete classes.
- Eliminate repeated initialization code by cloning pre-built prototypes.
- Produce complex objects more conveniently.
- Alternative to inheritance for configuration presets.

### Cons
- Cloning complex objects with circular references can be very tricky.

## Relations with Other Patterns

- Many designs start with Factory Method and evolve toward Abstract Factory, Prototype, or Builder.
- Abstract Factory classes are often based on Factory Methods, but Prototype can compose the methods instead.
- Prototype can help save copies of Commands into history.
- Designs heavy on Composite and Decorator can benefit from Prototype -- clone complex structures instead of rebuilding.
- Prototype isn't based on inheritance (no inheritance drawbacks), but requires complicated initialization. Factory Method is based on inheritance but needs no initialization step.
- Prototype can be a simpler alternative to Memento when the object's state is straightforward without external resource links.
- Abstract Factories, Builders, and Prototypes can all be implemented as Singletons.
