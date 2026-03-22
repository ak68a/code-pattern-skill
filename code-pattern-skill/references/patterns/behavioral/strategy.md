# Strategy

**Also known as:** Policy
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/strategy)

## Intent

The Strategy pattern defines a family of interchangeable algorithms, encapsulates each one in its own class, and allows the algorithm to be selected or swapped at runtime without altering the objects that use it.

## Problem

Suppose you are building a navigation application for travelers. The app centers on an interactive map, and one of its marquee features is automatic route planning: a user enters a destination and sees the optimal path on the map.

The initial release supports only driving routes, and car owners love it. In the next iteration, you add walking directions. Shortly after, you add public-transit routing. Down the road you plan cycling routes, scenic-tourist routes, and who knows what else.

From a business standpoint the app thrives, but the engineering side suffers. Every new routing algorithm gets crammed into the main navigator class, which balloons in size. A bug fix in one algorithm risks breaking another because they all share a single monolithic class. Merge conflicts multiply as team members all edit the same file. The class becomes fragile, hard to test, and painful to extend.

## Solution

The Strategy pattern prescribes extracting each algorithm into its own class -- called a **strategy** -- that conforms to a shared interface.

The original class (the **context**) stores a reference to one of these strategy objects and delegates the algorithmic work to it rather than executing the logic itself. The context does not choose which algorithm to use; that decision belongs to the client, which constructs the desired strategy and injects it into the context.

Because the context communicates with all strategies through the same interface (typically exposing a single execution method), it remains completely agnostic about which concrete strategy is active. New algorithms can be added, and existing ones can be modified, without touching the context or any other strategy.

In the navigation example, each routing algorithm would live in its own class with a common `buildRoute` method. The navigator simply calls `buildRoute` on whatever strategy it currently holds, renders the resulting waypoints on the map, and does not care whether the route was computed for a car, a bicycle, or a pedestrian.

## Real-World Analogy

Imagine you need to reach the airport. You could take a bus, hail a taxi, or ride your bicycle. Each option is a distinct transportation strategy. You select one based on your budget, schedule, or personal preference, but the goal -- arriving at the airport -- remains the same regardless of the strategy chosen.

## Structure

1. **Context** -- Holds a reference to a concrete strategy object and interacts with it exclusively through the strategy interface. The context provides a setter (or constructor parameter) so the active strategy can be replaced at any time.

2. **Strategy Interface** -- The contract shared by every algorithm variant. It typically declares a single method that the context invokes to run the algorithm.

3. **Concrete Strategies** -- Each class implements a different variant of the algorithm, all conforming to the strategy interface. This shared interface is what makes them interchangeable within the context.

4. **Execution** -- When the context needs the algorithm's result, it calls the execution method on its current strategy object. The context neither knows nor cares which concrete strategy is behind the interface or how the algorithm works internally.

5. **Client** -- Creates the appropriate concrete strategy and hands it to the context. The context exposes a setter so the client can swap strategies at runtime as needed.

## Pseudocode

In this example the context delegates arithmetic operations to interchangeable strategy objects.

```
// The strategy interface shared by all algorithm variants.
interface Strategy is
    method execute(a, b)

// Each concrete strategy encapsulates one algorithm.
class ConcreteStrategyAdd implements Strategy is
    method execute(a, b) is
        return a + b

class ConcreteStrategySubtract implements Strategy is
    method execute(a, b) is
        return a - b

class ConcreteStrategyMultiply implements Strategy is
    method execute(a, b) is
        return a * b

// The context works with strategies through the common interface.
class Context is
    private strategy: Strategy

    method setStrategy(Strategy strategy) is
        this.strategy = strategy

    method executeStrategy(int a, int b) is
        return strategy.execute(a, b)

// The client picks the right strategy based on user input
// and injects it into the context.
class ExampleApplication is
    method main() is
        Create context object.

        Read first number.
        Read second number.
        Read desired operation from user input.

        if (action == addition) then
            context.setStrategy(new ConcreteStrategyAdd())

        if (action == subtraction) then
            context.setStrategy(new ConcreteStrategySubtract())

        if (action == multiplication) then
            context.setStrategy(new ConcreteStrategyMultiply())

        result = context.executeStrategy(firstNumber, secondNumber)

        Print result.
```

## Applicability

- **Runtime algorithm selection.** Use Strategy when you need to switch between different variants of an algorithm inside an object on the fly. Associating the context with different strategy sub-objects lets you indirectly alter behavior at runtime.

- **Similar classes differing only by behavior.** Use Strategy when several classes are nearly identical except for how they perform some action. Extracting the varying behavior into a strategy hierarchy collapses the duplicate classes into one, eliminating redundant code.

- **Isolating algorithm details from business logic.** Use Strategy when you want to shield a class from the implementation specifics of algorithms it depends on. The pattern draws a clean boundary between the high-level policy and the low-level mechanism.

- **Eliminating large conditional blocks.** Use Strategy when a class contains a big conditional that selects among multiple variants of the same algorithm. Each branch becomes its own strategy class, and the context simply delegates to whichever strategy is active.

## How to Implement

1. In the context class, pinpoint the algorithm that changes frequently or the conditional that selects among algorithm variants.

2. Declare a strategy interface that all algorithm variants will share.

3. Extract each algorithm variant into its own class, all implementing the strategy interface.

4. Add a strategy-typed field to the context and provide a setter for it. The context should interact with the strategy solely through the interface. The context may also expose a secondary interface that lets the strategy access context data if needed.

5. Clients instantiate the appropriate strategy and inject it into the context, aligning the strategy choice with the behavior they expect.

## Pros and Cons

### Pros

- Algorithms can be swapped inside an object at runtime without restarting or reconfiguring.
- Implementation details of each algorithm are isolated from the code that consumes the algorithm.
- Composition replaces inheritance, leading to a flatter, more flexible design.
- Follows the Open/Closed Principle: new strategies can be added without modifying the context.

### Cons

- If there are only a handful of algorithms that seldom change, the extra classes and interfaces add unnecessary complexity.
- Clients bear the burden of understanding the differences between strategies so they can choose correctly.
- Many modern languages support first-class functions or lambdas, which can serve the same purpose as strategy objects but without the overhead of extra classes and interfaces.

## Relations with Other Patterns

- **Bridge, State, Strategy, and (partially) Adapter** share a structural resemblance -- all use composition to delegate work to another object. Despite the similar skeleton, each solves a fundamentally different problem. A pattern communicates intent, not just structure.
- **Command and Strategy** can look alike because both parameterize an object with behavior. Command, however, reifies an operation as an object to enable deferred execution, queuing, undo history, and remoting. Strategy simply swaps the algorithm used for a particular task.
- **Decorator** changes an object's outer wrapping (skin); **Strategy** changes an object's inner algorithm (guts).
- **Template Method** uses inheritance to let subclasses redefine individual steps of an algorithm; **Strategy** uses composition to swap the entire algorithm. Template Method is static and class-level; Strategy is dynamic and object-level.
- **State** can be seen as a specialization of Strategy. Both delegate to helper objects via composition. The distinction is that strategies are independent peers unaware of each other, while states know about sibling states and can autonomously initiate transitions.
