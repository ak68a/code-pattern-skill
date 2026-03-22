# Abstract Factory

**Category:** Creational
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/abstract-factory)

## Intent

Abstract Factory is a creational design pattern that lets you produce families of related objects without specifying their concrete classes.

## Problem

Consider a furniture shop simulator with product families: Chair + Sofa + CoffeeTable, available in variants like Modern, Victorian, and ArtDeco. You need to create individual furniture objects that match other objects of the same family -- customers get upset receiving non-matching furniture. Also, you don't want to change existing code when adding new products or families, since furniture vendors update catalogs frequently.

## Solution

First, explicitly declare interfaces for each distinct product of the product family (Chair, Sofa, CoffeeTable). All variants implement these interfaces. Then declare the Abstract Factory -- an interface with creation methods for all products in the family (`createChair`, `createSofa`, `createCoffeeTable`). These methods return abstract product types.

For each variant, create a separate factory class. `ModernFurnitureFactory` creates only `ModernChair`, `ModernSofa`, and `ModernCoffeeTable`. Client code works with both factories and products via abstract interfaces, never knowing the concrete class of what it receives.

The client doesn't care about the factory's class. Whether it's a Modern or Victorian chair, the client treats all chairs the same via the abstract `Chair` interface. The factory object is typically created at initialization based on configuration or environment settings.

## Structure

1. **Abstract Products** -- declare interfaces for a set of distinct but related products that make up a product family.
2. **Concrete Products** -- various implementations of abstract products, grouped by variants. Each abstract product (chair/sofa) must be implemented in all variants (Victorian/Modern).
3. **Abstract Factory** -- interface declaring a set of methods for creating each abstract product.
4. **Concrete Factories** -- implement creation methods. Each corresponds to a specific variant and creates only those product variants.
5. **Client** -- works with any concrete factory/product variant through abstract interfaces.

## Pseudocode

```
interface GUIFactory is
    method createButton():Button
    method createCheckbox():Checkbox

class WinFactory implements GUIFactory is
    method createButton():Button is
        return new WinButton()
    method createCheckbox():Checkbox is
        return new WinCheckbox()

class MacFactory implements GUIFactory is
    method createButton():Button is
        return new MacButton()
    method createCheckbox():Checkbox is
        return new MacCheckbox()

interface Button is
    method paint()

class WinButton implements Button is
    method paint() is
        // Render a button in Windows style.

class MacButton implements Button is
    method paint() is
        // Render a button in macOS style.

interface Checkbox is
    method paint()

class WinCheckbox implements Checkbox is
    method paint() is
        // Render a checkbox in Windows style.

class MacCheckbox implements Checkbox is
    method paint() is
        // Render a checkbox in macOS style.

class Application is
    private field factory: GUIFactory
    private field button: Button
    constructor Application(factory: GUIFactory) is
        this.factory = factory
    method createUI() is
        this.button = factory.createButton()
    method paint() is
        button.paint()

class ApplicationConfigurator is
    method main() is
        config = readApplicationConfigFile()
        if (config.OS == "Windows") then
            factory = new WinFactory()
        else if (config.OS == "Mac") then
            factory = new MacFactory()
        else
            throw new Exception("Error! Unknown operating system.")
        Application app = new Application(factory)
```

## Applicability

**Use when code needs to work with various families of related products, but shouldn't depend on concrete classes** -- they might be unknown beforehand or you want future extensibility. The Abstract Factory provides an interface for creating objects from each class of the product family.

**Consider when you have a class with a set of Factory Methods that blur its primary responsibility.** In a well-designed program each class is responsible for one thing. When a class deals with multiple product types, extract its factory methods into a standalone factory class or full Abstract Factory implementation.

## How to Implement

1. Map out a matrix of distinct product types versus variants of these products.
2. Declare abstract product interfaces for all product types. Make all concrete product classes implement these interfaces.
3. Declare the abstract factory interface with a set of creation methods for all abstract products.
4. Implement a set of concrete factory classes, one for each product variant.
5. Create factory initialization code somewhere in the app. It should instantiate one of the concrete factory classes depending on configuration or environment. Pass this factory object to all classes that construct products.
6. Scan through the code and find all direct calls to product constructors. Replace them with calls to the appropriate creation method on the factory object.

## Pros and Cons

### Pros
- Guarantees that products from a factory are compatible with each other.
- Avoids tight coupling between concrete products and client code.
- Single Responsibility Principle -- product creation code in one place.
- Open/Closed Principle -- new variants without breaking existing client code.

### Cons
- Code may become more complicated with many new interfaces and classes introduced alongside the pattern.

## Relations with Other Patterns

- Many designs start with Factory Method and evolve toward Abstract Factory, Prototype, or Builder.
- Builder focuses on constructing complex objects step by step. Abstract Factory specializes in creating families of related objects. Abstract Factory returns the product immediately; Builder lets you run additional construction steps before fetching the product.
- Abstract Factory classes are often based on a set of Factory Methods, but you can also use Prototype to compose the methods.
- Abstract Factory can serve as an alternative to Facade when you only want to hide how subsystem objects are created.
- You can use Abstract Factory with Bridge when some abstractions defined by Bridge can only work with specific implementations.
- Abstract Factories, Builders, and Prototypes can all be implemented as Singletons.
