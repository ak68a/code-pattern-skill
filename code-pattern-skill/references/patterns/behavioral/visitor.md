# Visitor

**Also known as:** Double Dispatch
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/visitor)

## Intent

The Visitor pattern separates algorithms from the object structures they operate on. It lets you define new operations on a set of objects without modifying the classes of those objects, by placing the new behavior in a standalone visitor class.

## Problem

Picture an application that manages geographic information stored as a large graph. Each node in the graph represents a real-world entity -- a city, an industrial zone, a tourist attraction -- and edges represent the roads connecting them. Under the hood, each node type has its own class, and each specific node is an object.

A new requirement arrives: export the entire graph to XML. The straightforward plan is to add an `exportToXml` method to every node class and then recursively walk the graph, calling that method on each node. Polymorphism keeps the traversal code clean.

But the system architect blocks the change. The node classes are in production, and altering them risks introducing bugs. Furthermore, the architect argues that XML export logic has nothing to do with the core responsibility of geodata classes -- it would be an alien concern cluttering otherwise focused code. And it is easy to foresee that the marketing department will soon request additional export formats or other cross-cutting operations, each of which would force yet another round of changes to those same fragile classes.

## Solution

The Visitor pattern says: instead of stuffing new behavior into the existing element classes, package it in a separate **visitor** class. The original object that needs the behavior done to it is passed as an argument to a method on the visitor, giving the visitor access to all the data it needs.

When the behavior must vary by element type -- XML export logic differs for a city node vs. an industry node, for example -- the visitor class declares a distinct method for each concrete element type.

The challenge is dispatching to the correct visitor method. Because the visitor methods have different parameter types, standard polymorphism on the element hierarchy cannot select the right one. Method overloading is also insufficient: at compile time the concrete type of a node reference is often unknown, so the language's overload resolution falls back to the base type.

The Visitor pattern solves this with **double dispatch**. Each element class implements a small `accept` method that receives a visitor and calls back the visitor method matching its own type. Because `accept` is executed on the concrete element (which knows its own class), it can call the precisely correct visitor method -- no conditionals required.

This means element classes do need one small modification: adding the `accept` method. But this change is trivial, and once it is in place, any number of new behaviors can be added simply by creating new visitor classes -- without ever touching the element classes again.

A shared Visitor interface ensures that all element classes can work with any visitor implementation, making the system open for extension.

## Real-World Analogy

Think of a seasoned insurance agent who canvasses a neighborhood, visiting each building. Depending on what occupies the building, the agent offers a different product:

- Residential building: medical insurance.
- Bank: theft insurance.
- Coffee shop: fire and flood insurance.

The agent (visitor) adjusts his behavior based on the type of establishment (element) he visits, without the establishments needing to know anything about insurance.

## Structure

1. **Visitor Interface** -- Declares a set of visiting methods, one for each concrete element type. In languages that support overloading the methods may share a name but differ in parameter type; otherwise they use distinct names.

2. **Concrete Visitors** -- Each one implements all visiting methods, providing a different behavior variant tailored to each element type. A concrete visitor effectively represents one complete operation spread across the element hierarchy.

3. **Element Interface** -- Declares an `accept` method that takes a visitor as its parameter. This is the entry point for the double-dispatch mechanism.

4. **Concrete Elements** -- Each implements `accept` by calling the visitor method that corresponds to its own class. Even if a base class provides a default `accept`, every subclass must override it to ensure the correct visitor method is invoked.

5. **Client** -- Typically works with elements through an abstract interface (e.g., iterating over a Composite tree). It creates a visitor, then passes it to each element via `accept`. The client does not need to know the concrete element types.

## Pseudocode

This example adds XML export capability to a hierarchy of geometric shapes without modifying the shape classes themselves (beyond the one-time addition of `accept`).

```
// The element interface includes an accept method alongside
// the element's own domain methods.
interface Shape is
    method move(x, y)
    method draw()
    method accept(v: Visitor)

// Each concrete element calls the visitor method matching its type.
class Dot implements Shape is
    // ...
    method accept(v: Visitor) is
        v.visitDot(this)

class Circle implements Shape is
    // ...
    method accept(v: Visitor) is
        v.visitCircle(this)

class Rectangle implements Shape is
    // ...
    method accept(v: Visitor) is
        v.visitRectangle(this)

class CompoundShape implements Shape is
    // ...
    method accept(v: Visitor) is
        v.visitCompoundShape(this)

// The visitor interface has one method per concrete element type.
interface Visitor is
    method visitDot(d: Dot)
    method visitCircle(c: Circle)
    method visitRectangle(r: Rectangle)
    method visitCompoundShape(cs: CompoundShape)

// A concrete visitor encapsulates one operation across the
// entire shape hierarchy. It can accumulate intermediate state
// as it traverses a complex object structure.
class XMLExportVisitor implements Visitor is
    method visitDot(d: Dot) is
        // Emit the dot's ID and center coordinates as XML.

    method visitCircle(c: Circle) is
        // Emit the circle's ID, center, and radius as XML.

    method visitRectangle(r: Rectangle) is
        // Emit the rectangle's ID, origin, width, and height as XML.

    method visitCompoundShape(cs: CompoundShape) is
        // Emit the compound shape's ID and its children's IDs as XML.

// The client iterates over elements and passes the visitor to each.
class Application is
    field allShapes: array of Shape

    method export() is
        exportVisitor = new XMLExportVisitor()

        foreach (shape in allShapes) do
            shape.accept(exportVisitor)
```

## Applicability

- **Operations over heterogeneous object structures.** Use Visitor when you need to perform an operation across a collection of objects belonging to different classes (for instance, traversing a Composite tree). The visitor lets you define one method per element type, so the correct behavior is dispatched automatically.

- **Keeping core classes focused.** Use Visitor to extract auxiliary or cross-cutting behaviors out of domain classes, keeping each class centered on its primary responsibility.

- **Behavior relevant to only some element types.** Use Visitor when a new operation applies to certain classes in a hierarchy but not others. Implement the relevant visiting methods with real logic and leave the rest as no-ops.

## How to Implement

1. Declare the visitor interface with one visiting method per concrete element class in the program.

2. Declare the element interface (or augment the existing base class) with an `accept` method that takes a visitor parameter.

3. Implement `accept` in every concrete element class. Each implementation simply calls the visiting method on the incoming visitor that corresponds to the element's own type.

4. Element classes should interact with visitors only through the visitor interface. Visitors, however, must be aware of all concrete element classes because those types appear as method parameter types.

5. For each new operation, create a concrete visitor class and implement all visiting methods. If the visitor needs access to private element data, you can either widen the element's API, or nest the visitor within the element class (if the language allows it).

6. The client creates visitor instances and delivers them to elements through the `accept` method.

## Pros and Cons

### Pros

- Follows the Open/Closed Principle: new operations can be added to an object structure without modifying the element classes.
- Follows the Single Responsibility Principle: multiple variants of the same cross-cutting behavior are consolidated in one visitor class rather than scattered across element classes.
- A visitor can accumulate state as it traverses a complex structure, which is valuable when walking object trees or graphs.

### Cons

- Every time a new element class is added to or removed from the hierarchy, all existing visitor classes must be updated.
- Visitors may lack access to private fields and methods of the elements they operate on, potentially requiring the element's encapsulation to be loosened.

## Relations with Other Patterns

- **Visitor as a powerful Command.** You can think of Visitor as a generalized Command whose operations span objects of many different classes.
- **Visitor and Composite.** Visitor is frequently used to perform operations across all nodes of a Composite tree.
- **Visitor and Iterator.** Combining Visitor with Iterator lets you traverse a complex data structure and apply an operation to each element, even when the elements are of disparate types.
