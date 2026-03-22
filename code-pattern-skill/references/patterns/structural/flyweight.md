# Flyweight

**Also known as:** Cache
**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/flyweight)

## Intent

Flyweight is a structural design pattern that lets you fit more objects into available RAM by sharing common parts of state between multiple objects instead of keeping all data in each object.

## Problem

A video game with a realistic particle system (bullets, missiles, shrapnel) crashes on machines with limited RAM. Each particle is a separate object with plenty of data. The color and sprite fields consume the most memory and store nearly identical data across all particles (all bullets have the same color and sprite).

## Solution

Separate object state into **intrinsic state** (constant data living within the object; read-only) and **extrinsic state** (altered from outside; context-dependent). Stop storing extrinsic state inside the object. Pass it to specific methods that rely on it. Only intrinsic state stays within the object, letting you reuse it in different contexts.

For the particle system, only three flyweight objects are needed (bullet, missile, shrapnel), each storing shared intrinsic state (color, sprite). Extrinsic state (coordinates, movement vector, speed) moves to the context.

**Extrinsic state storage:** Typically moves to the container object (e.g., the `Game` object). Create a separate context class storing extrinsic state alongside a reference to the flyweight. This requires just a single array in the container. The contextual objects are much smaller than the original objects.

**Immutability:** Since the same flyweight can be used in different contexts, its state must not be modified. Initialize via constructor parameters only. No setters or public fields.

**Flyweight factory:** A factory manages a pool of existing flyweights. It accepts intrinsic state from a client, searches for a matching existing flyweight, returns it if found, or creates a new one and adds it to the pool.

## Structure

1. **Flyweight** -- contains the intrinsic state (shared, immutable) that can be shared between multiple objects. The state stored inside is called intrinsic; state passed to methods is called extrinsic.
2. **Context** -- contains the extrinsic state (unique per object). When paired with a flyweight, represents the full state of the original object.
3. **Flyweight Factory** -- manages a pool of existing flyweights. Clients don't create flyweights directly; they call the factory with the desired intrinsic state. The factory returns an existing match or creates a new one.
4. **Client** -- calculates or stores the extrinsic state. From the client's perspective, a flyweight is a template configured at runtime via contextual data passed to method parameters.

## Pseudocode

```
// Flyweight -- stores shared intrinsic state
class TreeType is
    field name
    field color
    field texture
    constructor TreeType(name, color, texture) { ... }
    method draw(canvas, x, y) is
        // Create bitmap of given type, color, texture.
        // Draw bitmap on canvas at X and Y coords.

// Flyweight factory -- manages pool
class TreeFactory is
    static field treeTypes: collection of tree types
    static method getTreeType(name, color, texture) is
        type = treeTypes.find(name, color, texture)
        if (type == null)
            type = new TreeType(name, color, texture)
            treeTypes.add(type)
        return type

// Context -- stores extrinsic state
class Tree is
    field x, y
    field type: TreeType
    constructor Tree(x, y, type) { ... }
    method draw(canvas) is
        type.draw(canvas, this.x, this.y)

// Client
class Forest is
    field trees: collection of Trees
    method plantTree(x, y, name, color, texture) is
        type = TreeFactory.getTreeType(name, color, texture)
        tree = new Tree(x, y, type)
        trees.add(tree)
    method draw(canvas) is
        foreach (tree in trees) do
            tree.draw(canvas)
```

## Applicability

**Use only when your program must support a huge number of objects which barely fit into available RAM.** The benefit depends on how and where it's used. Most useful when:
- Application spawns a huge number of similar objects.
- This drains all available RAM on the target device.
- Objects contain duplicate states that can be extracted and shared.

## How to Implement

1. Divide fields of the class that will become a flyweight into: intrinsic state (unchanging, duplicated across many objects) and extrinsic state (contextual, unique per object).
2. Leave intrinsic state fields in the class. Make them immutable -- initial values only inside the constructor.
3. Go over methods using extrinsic state fields. For each field, introduce a new parameter and use it instead.
4. Optionally, create a factory class to manage the flyweight pool. Check for existing flyweights before creating new ones.
5. Client must store or calculate extrinsic state values. For convenience, extrinsic state and the flyweight reference may be moved to a separate context class.

## Pros and Cons

### Pros
- Save lots of RAM when you have tons of similar objects.

### Cons
- Trading RAM for CPU cycles when context data needs recalculation each time a flyweight method is called.
- Code becomes much more complicated. New team members will wonder why state was separated this way.

## Relations with Other Patterns

- Shared leaf nodes of a Composite tree can be implemented as Flyweights to save RAM.
- Flyweight shows how to make many little objects; Facade shows how to make a single object representing an entire subsystem.
- Flyweight resembles Singleton if you reduce all shared states to one flyweight. Key differences: (1) one Singleton instance vs. multiple Flyweight instances with different intrinsic states; (2) Singleton can be mutable, Flyweight objects are immutable.
