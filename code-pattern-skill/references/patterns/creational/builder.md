# Builder

**Category:** Creational
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/builder)

## Intent

Builder is a creational design pattern that lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.

## Problem

Complex objects requiring step-by-step initialization of many fields and nested objects lead to either monstrous constructors with lots of parameters ("telescoping constructors") or an explosion of subclasses to cover all combinations. For example, a `House` object needs walls, floor, door, windows, roof -- but also potentially a backyard, heating system, plumbing, electrical wiring. Each combination (e.g., `HouseWithGarageAndPool`) would be a separate subclass or a giant constructor with mostly-unused parameters like `new House(4, 1, null, null, true, false, null)`.

## Solution

Extract the object construction code into separate objects called builders. The pattern organizes construction into a set of steps (`buildWalls`, `buildDoor`, etc.). You execute only the steps necessary for a particular configuration.

Different builder classes can implement the same steps differently. For example, one builder builds with wood and glass, another with stone and iron, another with gold and diamonds. Calling the same steps produces different products.

**Director:** An optional class that defines the order of construction steps. The director class defines common construction routines you can reuse across your program. The client associates a builder with the director, launches construction, and gets the result from the builder. The director hides product construction details from the client.

## Structure

1. **Builder** -- interface declaring product construction steps common to all builder types.
2. **Concrete Builders** -- provide different implementations of construction steps. May produce products that don't follow the common interface.
3. **Products** -- resulting objects. Products from different builders don't have to belong to the same class hierarchy.
4. **Director** -- defines the order in which to call construction steps to create and reuse specific product configurations.
5. **Client** -- associates a builder object with the director. Usually done once via the director's constructor.

## Pseudocode

```
class Car is
    // A car can have GPS, trip computer, various seats.

class Manual is
    // User manual corresponding to the car's configuration.

interface Builder is
    method reset()
    method setSeats(...)
    method setEngine(...)
    method setTripComputer(...)
    method setGPS(...)

class CarBuilder implements Builder is
    private field car:Car

    constructor CarBuilder() is
        this.reset()

    method reset() is
        this.car = new Car()

    method setSeats(...) is
        // Set the number of seats in the car.

    method setEngine(...) is
        // Install a given engine.

    method setTripComputer(...) is
        // Install a trip computer.

    method setGPS(...) is
        // Install GPS.

    method getProduct():Car is
        product = this.car
        this.reset()
        return product

class CarManualBuilder implements Builder is
    private field manual:Manual

    constructor CarManualBuilder() is
        this.reset()

    method reset() is
        this.manual = new Manual()

    method setSeats(...) is
        // Document car seat features.

    method setEngine(...) is
        // Add engine instructions.

    method setTripComputer(...) is
        // Add trip computer instructions.

    method setGPS(...) is
        // Add GPS instructions.

    method getProduct():Manual is
        // Return the manual and reset the builder.

class Director is
    method constructSportsCar(builder: Builder) is
        builder.reset()
        builder.setSeats(2)
        builder.setEngine(new SportEngine())
        builder.setTripComputer(true)
        builder.setGPS(true)

    method constructSUV(builder: Builder) is
        // ...

class Application is
    method makeCar() is
        director = new Director()

        CarBuilder builder = new CarBuilder()
        director.constructSportsCar(builder)
        Car car = builder.getProduct()

        CarManualBuilder builder = new CarManualBuilder()
        director.constructSportsCar(builder)
        Manual manual = builder.getProduct()
```

## Applicability

**Use to eliminate "telescoping constructors."** Constructors with ten optional parameters are inconvenient. Builder lets you build objects step by step, using only those steps you need.

**Use when you want different representations of some product** (e.g., stone and wooden houses). When construction involves similar steps that differ in details, the base builder interface defines all possible steps and concrete builders implement them for particular representations.

**Use to construct Composite trees or other complex objects.** Builder lets you construct products step by step. You can defer execution of some steps, or call steps recursively for building object trees. A builder doesn't expose the unfinished product during construction.

## How to Implement

1. Define the common construction steps for building all available product representations.
2. Declare these steps in the base builder interface.
3. Create a concrete builder class for each product representation and implement their construction steps. Include a method for fetching the result (can't be in the interface if products don't share a common interface).
4. Consider creating a director class to encapsulate various construction routines.
5. Client creates both builder and director. Before construction starts, the client passes a builder to the director.
6. Construction result can be obtained from the director (if all products share an interface) or from the builder.

## Pros and Cons

### Pros
- Construct objects step by step, defer construction steps, or run steps recursively.
- Reuse the same construction code for various representations.
- Single Responsibility Principle -- isolate complex construction code from business logic.

### Cons
- Overall code complexity increases since the pattern requires creating multiple new classes.

## Relations with Other Patterns

- Many designs start with Factory Method and evolve toward Abstract Factory, Prototype, or Builder.
- Builder focuses on step-by-step construction; Abstract Factory creates families of related objects. Abstract Factory returns products immediately; Builder allows additional construction steps.
- Builder can create complex Composite trees via recursive construction steps.
- Builder can be combined with Bridge: the director plays the role of the abstraction, while different builders act as implementations.
- Abstract Factories, Builders, and Prototypes can all be implemented as Singletons.
