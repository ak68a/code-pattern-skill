# Bridge

**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/bridge)

## Intent

Bridge is a structural design pattern that lets you split a large class or a set of closely related classes into two separate hierarchies -- abstraction and implementation -- which can be developed independently of each other.

## Problem

Say you have a `Shape` class with subclasses `Circle` and `Square`. You want to add colors, so you plan `Red` and `Blue` subclasses. Since you already have two shapes, you'd need four combinations: `BlueCircle`, `RedSquare`, etc. Adding a triangle means two more subclasses; adding a new color means three more. The hierarchy grows exponentially with each new dimension.

## Solution

This problem occurs because we're extending classes in two independent dimensions: form and color. The Bridge pattern switches from inheritance to composition. Extract one dimension into a separate class hierarchy. The original classes reference an object of the new hierarchy instead of containing all state and behaviors.

Extract color into its own class with subclasses `Red` and `Blue`. `Shape` gets a reference to a color object. Now shape delegates color-related work to the linked color object. That reference acts as a bridge between the `Shape` and `Color` hierarchies. Adding new colors doesn't require changing shapes, and vice versa.

**Abstraction** (high-level control layer) delegates work to the **Implementation** (low-level platform layer). For example, a GUI (abstraction) calls operating system API methods (implementation). You can extend the app in two directions independently: different GUIs and different APIs.

## Real-World Analogy

Remote controls (abstraction) and devices (implementation). A basic remote has two buttons; an advanced remote adds a touchscreen. Both work with any device (TV, Radio) through a common device interface. The remote doesn't need to know the device's internals.

## Structure

1. **Abstraction** -- provides high-level control logic, relies on the implementation object for low-level work.
2. **Implementation** -- interface common to all concrete implementations. Abstraction communicates with implementation only via methods declared here.
3. **Concrete Implementations** -- contain platform-specific code.
4. **Refined Abstractions** -- provide variants of control logic, working with implementations via the general interface.
5. **Client** -- links the abstraction with an implementation object.

## Pseudocode

```
class RemoteControl is
    protected field device: Device
    constructor RemoteControl(device: Device) is
        this.device = device
    method togglePower() is
        if (device.isEnabled()) then
            device.disable()
        else
            device.enable()
    method volumeDown() is
        device.setVolume(device.getVolume() - 10)
    method volumeUp() is
        device.setVolume(device.getVolume() + 10)
    method channelDown() is
        device.setChannel(device.getChannel() - 1)
    method channelUp() is
        device.setChannel(device.getChannel() + 1)

class AdvancedRemoteControl extends RemoteControl is
    method mute() is
        device.setVolume(0)

interface Device is
    method isEnabled()
    method enable()
    method disable()
    method getVolume()
    method setVolume(percent)
    method getChannel()
    method setChannel(channel)

class Tv implements Device is
    // ...

class Radio implements Device is
    // ...

// Client code
tv = new Tv()
remote = new RemoteControl(tv)
remote.togglePower()

radio = new Radio()
remote = new AdvancedRemoteControl(radio)
```

## Applicability

**Use to divide and organize a monolithic class that has several variants of some functionality** (e.g., working with various database servers). Split the monolithic class into several hierarchies that can be changed independently, simplifying maintenance and minimizing risk of breaking existing code.

**Use when you need to extend a class in several orthogonal (independent) dimensions.** Extract a separate class hierarchy for each dimension. The original class delegates related work to objects in those hierarchies.

**Use if you need to switch implementations at runtime.** The Bridge pattern lets you replace the implementation object inside the abstraction by simply assigning a new value to a field. (This is why people often confuse Bridge with Strategy -- but they communicate different intents and problems.)

## How to Implement

1. Identify the orthogonal dimensions in your classes (abstraction/platform, domain/infrastructure, front-end/back-end).
2. Define operations the client needs in the base abstraction class.
3. Determine operations available on all platforms. Declare them in the general implementation interface.
4. Create concrete implementation classes for all platforms, following the implementation interface.
5. Add a reference field for the implementation type inside the abstraction class. Delegate most work to the implementation object.
6. If you have several variants of high-level logic, create refined abstractions by extending the base abstraction class.
7. Client code passes an implementation to the abstraction's constructor, then works only with the abstraction.

## Pros and Cons

### Pros
- Create platform-independent classes and apps.
- Client code works with high-level abstractions, not exposed to platform details.
- Open/Closed Principle -- introduce new abstractions and implementations independently.
- Single Responsibility Principle -- focus on high-level logic in the abstraction and platform details in the implementation.

### Cons
- May overcomplicate code when applied to a highly cohesive class.

## Relations with Other Patterns

- Bridge is designed up-front for independent development. Adapter is commonly used with existing apps to make incompatible classes work together.
- Bridge, State, Strategy, and Adapter have very similar structures (composition-based delegation) but solve different problems.
- Abstract Factory can be used with Bridge when some abstractions can only work with specific implementations. Abstract Factory encapsulates these relations.
- Builder can be combined with Bridge: the director plays the abstraction role, different builders act as implementations.
