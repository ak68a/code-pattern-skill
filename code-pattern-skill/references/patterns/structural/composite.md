# Composite

**Also known as:** Object Tree
**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/composite)

## Intent

Composite is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects.

## Problem

Consider an ordering system with `Products` and `Boxes`. A `Box` can contain several `Products` and smaller `Boxes`, which can hold more `Products` or even smaller `Boxes`. To determine total price, you'd need to know all classes, nesting levels, and other details beforehand -- making the direct approach awkward or impossible.

## Solution

Work with `Products` and `Boxes` through a common interface declaring a method for calculating total price. For a product, it returns the product's price. For a box, it goes over each item, asks its price, and returns a total. If an item is a smaller box, that box also goes over its contents recursively. A box can even add extra cost (packaging).

The key benefit: you don't need to care about concrete classes. You treat everything the same via the common interface. Objects themselves pass requests down the tree.

## Real-World Analogy

Military hierarchies: army -> divisions -> brigades -> platoons -> squads -> soldiers. Orders are given at the top and passed down each level until every soldier knows what to do.

## Structure

1. **Component** -- interface describing operations common to both simple and complex elements of the tree.
2. **Leaf** -- basic element with no sub-elements. Usually does most of the real work since it has no one to delegate to.
3. **Container (Composite)** -- element with sub-elements (leaves or other containers). Doesn't know concrete classes of its children. Works with sub-elements via the component interface. Delegates work to sub-elements, processes intermediate results, returns the final result.
4. **Client** -- works with all elements through the component interface, treating simple and complex elements the same way.

## Pseudocode

```
interface Graphic is
    method move(x, y)
    method draw()

class Dot implements Graphic is
    field x, y
    constructor Dot(x, y) { ... }
    method move(x, y) is
        this.x += x, this.y += y
    method draw() is
        // Draw a dot at X and Y.

class Circle extends Dot is
    field radius
    constructor Circle(x, y, radius) { ... }
    method draw() is
        // Draw a circle at X and Y with radius R.

class CompoundGraphic implements Graphic is
    field children: array of Graphic

    method add(child: Graphic) is
        // Add a child to the array of children.
    method remove(child: Graphic) is
        // Remove a child from the array of children.
    method move(x, y) is
        foreach (child in children) do
            child.move(x, y)
    method draw() is
        // 1. For each child component:
        //     - Draw the component.
        //     - Update the bounding rectangle.
        // 2. Draw a dashed rectangle using the bounding
        // coordinates.

class ImageEditor is
    field all: CompoundGraphic

    method load() is
        all = new CompoundGraphic()
        all.add(new Dot(1, 2))
        all.add(new Circle(5, 3, 10))

    method groupSelected(components: array of Graphic) is
        group = new CompoundGraphic()
        foreach (component in components) do
            group.add(component)
            all.remove(component)
        all.add(group)
        all.draw()
```

## Applicability

**Use when you have to implement a tree-like object structure.** The pattern provides leaves and containers sharing a common interface. Containers can be composed of both leaves and other containers, enabling nested recursive structures.

**Use when you want client code to treat both simple and complex elements uniformly.** All elements share a common interface, so the client doesn't worry about the concrete class of objects it works with.

## How to Implement

1. Ensure the core model can be represented as a tree. Break it into simple elements (leaves) and containers. Containers must hold both simple elements and other containers.
2. Declare the component interface with methods meaningful for both simple and complex components.
3. Create a leaf class for simple elements. A program may have multiple different leaf classes.
4. Create a container class for complex elements. Add an array field for sub-element references, declared with the component interface type. Delegate work to sub-elements in method implementations.
5. Define methods for adding and removing child elements in the container. These can be declared in the component interface (violating Interface Segregation Principle but enabling uniform treatment).

## Pros and Cons

### Pros
- Work with complex tree structures conveniently using polymorphism and recursion.
- Open/Closed Principle -- introduce new element types without breaking existing code.

### Cons
- May be difficult to provide a common interface for classes whose functionality differs too much. Can lead to overgeneralization, making the component interface harder to comprehend.

## Relations with Other Patterns

- Builder can create complex Composite trees via recursive construction steps.
- Chain of Responsibility is often used with Composite -- when a leaf gets a request, it can pass it through the chain of parent components to the root.
- Iterators can traverse Composite trees.
- Visitor can execute an operation over an entire Composite tree.
- Shared leaf nodes can be implemented as Flyweights to save RAM.
- Composite and Decorator have similar structure diagrams (recursive composition). A Decorator is like a Composite but with only one child. Decorator adds responsibilities; Composite sums up children's results. They can cooperate: use Decorator to extend specific objects in a Composite tree.
- Designs heavy on Composite and Decorator can benefit from Prototype -- clone complex structures instead of rebuilding.
