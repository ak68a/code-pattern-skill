# Template Method

**Also known as:** Template
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/template-method)

## Intent

The Template Method pattern defines the overall skeleton of an algorithm in a base class, deferring the implementation of specific steps to subclasses. Subclasses can customize individual steps without altering the algorithm's overarching structure or the order in which steps execute.

## Problem

Imagine you are developing a data-mining application that ingests corporate documents in multiple formats -- PDF, DOC, and CSV -- and extracts structured data from them.

The first version handles only DOC files. A subsequent release adds CSV support, and a later one adds PDF. After all three are working, you notice that the three processing classes share a great deal of duplicated code. While the low-level logic for parsing each format is unique, the higher-level workflow -- opening a file, extracting raw data, analyzing it, and assembling a report -- is virtually identical across all three.

On top of the duplication, the client code is littered with conditionals that inspect the document type and dispatch to the right processor. If all three processors shared a common base class or interface, you could eliminate those conditionals and rely on polymorphism instead.

## Solution

The Template Method pattern addresses this by decomposing the algorithm into a sequence of discrete steps, representing each step as a method, and orchestrating them from a single **template method** in an abstract base class.

Some steps are declared `abstract`, forcing every subclass to supply its own implementation. Other steps provide a sensible default that subclasses may optionally override. The template method itself is typically marked `final` (or equivalent) so that subclasses cannot change the step ordering.

In the data-mining example, you would create a base class whose template method calls `openFile`, `extractData`, `parseData`, `analyzeData`, and `composeReport` in sequence. The format-specific steps (`openFile`, `extractData`, `parseData`) are abstract, while the format-independent steps (`analyzeData`, `composeReport`) live in the base class with shared implementations.

The pattern recognizes three categories of steps:

- **Abstract steps** -- Must be overridden by every subclass; there is no default behavior.
- **Optional steps** -- Have a default implementation that subclasses can override when needed.
- **Hooks** -- Optional steps with an empty body. They serve as extension points placed before or after key stages of the algorithm, letting subclasses inject additional behavior without being forced to.

## Real-World Analogy

Think about a standardized architectural blueprint for mass-produced houses. The blueprint defines the building sequence -- foundation, framing, walls, plumbing, electrical -- but permits the future homeowner to adjust specific details: choosing tile vs. hardwood, picking cabinet styles, or reconfiguring a non-load-bearing wall. The overall construction process (the template) stays the same; only selected steps are customized.

## Structure

1. **Abstract Class** -- Contains the template method, which orchestrates calls to the algorithm's steps in a fixed order. Steps may be abstract (requiring subclass implementation) or concrete (providing a default). The template method itself should not be overridable.

2. **Concrete Classes** -- Override the abstract steps and optionally replace default implementations of optional steps or hooks. Concrete classes must not override the template method itself.

## Pseudocode

This example uses the Template Method to provide a reusable AI skeleton for a strategy video game. Different races share the same high-level turn structure -- gather resources, construct buildings, train units, attack -- but vary in the details of each phase.

```
// The abstract class defines the template method and declares
// the steps that subclasses must or may override.
class GameAI is
    // The template method: defines the turn sequence.
    method turn() is
        collectResources()
        buildStructures()
        buildUnits()
        attack()

    // A step with a default implementation shared by all subclasses.
    method collectResources() is
        foreach (s in this.builtStructures) do
            s.collect()

    // Abstract steps that each race must implement.
    abstract method buildStructures()
    abstract method buildUnits()

    // Another step with a default implementation.
    method attack() is
        enemy = closestEnemy()
        if (enemy == null)
            sendScouts(map.center)
        else
            sendWarriors(enemy.position)

    abstract method sendScouts(position)
    abstract method sendWarriors(position)

// Orcs: aggressive race with custom build and combat logic.
class OrcsAI extends GameAI is
    method buildStructures() is
        if (there are some resources) then
            // Build farms, then barracks, then a stronghold.

    method buildUnits() is
        if (there are plenty of resources) then
            if (there are no scouts)
                // Build a peon and assign it to the scout group.
            else
                // Build a grunt and assign it to the warrior group.

    method sendScouts(position) is
        if (scouts.length > 0) then
            // Send scouts to the given position.

    method sendWarriors(position) is
        if (warriors.length > 5) then
            // Send warriors to the given position.

// Monsters: override even the default steps since monsters
// neither collect resources nor build anything.
class MonstersAI extends GameAI is
    method collectResources() is
        // Monsters do not collect resources.

    method buildStructures() is
        // Monsters do not build structures.

    method buildUnits() is
        // Monsters do not train units.
```

## Applicability

- **Controlled extensibility.** Use Template Method when you want clients to extend only individual steps of an algorithm, not the algorithm's overall structure. The base class locks down the step sequence while subclasses fill in or adjust specific steps.

- **Near-identical algorithms with minor variations.** Use Template Method when multiple classes contain algorithms that are almost the same except for a few steps. Pulling the shared skeleton into a base class eliminates duplication; the divergent parts remain in subclasses.

## How to Implement

1. Study the target algorithm and determine whether it can be decomposed into steps. Identify which steps are invariant across all variants (common) and which differ (unique).

2. Create an abstract base class. Declare the template method, which calls the step methods in the correct sequence. Consider making the template method `final` to prevent subclasses from reordering steps.

3. Not every step needs to be abstract. Steps that have a reasonable default can be implemented directly in the base class; subclasses simply inherit them.

4. Consider adding hooks -- empty methods placed before or after critical steps -- that subclasses can optionally override to inject cross-cutting behavior.

5. For each algorithm variant, create a concrete subclass. It must implement all abstract steps and may override optional steps or hooks as needed.

## Pros and Cons

### Pros

- Clients can customize selected parts of a large algorithm without being affected by changes to other parts.
- Duplicate code that is common across algorithm variants is consolidated in the base class.

### Cons

- Some clients may feel constrained by the fixed skeleton if it does not fit their needs.
- Overriding a default step in a subclass to make it a no-op can violate the Liskov Substitution Principle.
- Template methods with many steps become difficult to maintain as the number of overridable steps grows.

## Relations with Other Patterns

- **Factory Method** is a specialized form of Template Method. A Factory Method can also serve as one step within a larger Template Method.
- **Template Method and Strategy** solve similar problems through different mechanisms. Template Method uses inheritance: subclasses override steps of an algorithm defined in a base class. Strategy uses composition: the context delegates the algorithm to an interchangeable strategy object. Template Method is static and operates at the class level; Strategy is dynamic and operates at the object level, enabling runtime algorithm swaps.
