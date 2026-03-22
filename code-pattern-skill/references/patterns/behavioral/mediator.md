# Mediator

**Also known as:** Intermediary, Controller
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/mediator)

## Intent

Mediator is a behavioral pattern that reduces tangled dependencies between interacting objects by funneling all communication through a central coordinating object. Components no longer reference each other directly; they only know about the mediator.

## Problem

Imagine a dialog form for editing customer profiles. It contains text fields, checkboxes, buttons, and other controls. Some of these controls interact with one another in complex ways. For example, checking the "I have a dog" checkbox might reveal a hidden text field for entering the dog's name. The submit button needs to validate every field before saving the form.

When you implement these interaction rules directly inside the form controls, each control becomes tightly coupled to the others it interacts with. The checkbox knows about the text field, the submit button knows about every input field, and so on. This coupling makes individual controls impossible to reuse in other forms. If you want to use that same checkbox class in a different dialog, you cannot -- it drags along dependencies on the dog-name text field and everything else from the original form. You are forced to bring the entire ensemble or nothing at all.

As the form evolves and new interactions are introduced, the dependency graph between controls becomes increasingly chaotic. Modifying one control's behavior risks breaking half a dozen others. The code becomes brittle and virtually unmaintainable.

## Solution

The Mediator pattern eliminates direct communication between components. Instead of calling methods on each other, components send notifications to a mediator object, which then decides which other components should react and how.

In the profile-editing form example, the dialog class itself serves as a natural mediator. It already knows about all its child controls, so no new dependencies need to be introduced. The submit button, instead of individually validating every field, simply notifies the dialog that it was clicked. The dialog then orchestrates validation, either performing it directly or delegating to the relevant controls.

This restructuring transforms a tangled web of dependencies into a star topology, where every component points only to the mediator. To make the pattern even more flexible, you can extract a common mediator interface. Components interact with the mediator through this interface, so swapping in a different mediator (for a different dialog or a different context) requires no changes to the components themselves.

The net effect is that each component class becomes self-contained and reusable. Its only external dependency is the mediator interface. The complex interaction logic that previously polluted dozens of component classes is consolidated in one place -- the concrete mediator -- where it can be understood, tested, and modified in isolation.

## Real-World Analogy

Aircraft approaching or departing an airport do not negotiate directly with each other about landing sequences or runway assignments. Instead, all communication passes through an air traffic control tower. The controller in the tower has a complete picture of the airspace, knows the position and intent of every aircraft, and issues instructions accordingly. Without this centralized coordinator, every pilot would need to track every other nearby aircraft, leading to chaos and a dramatic increase in collision risk. The control tower is the mediator: it absorbs the complexity of coordination so that individual pilots can focus on flying.

## Structure

1. **Components** -- Classes containing business logic. Each component holds a reference to the mediator, typed as the mediator interface. Components are unaware of each other and of the concrete mediator class. This makes them reusable across different programs by simply supplying a different mediator.

2. **Mediator Interface** -- Declares the communication protocol, typically a single notification method. Components call this method to inform the mediator of events, passing contextual information (including a reference to themselves) as arguments. The interface must be designed so that no coupling is introduced between the receiving component and the sender's class.

3. **Concrete Mediators** -- Contain the coordination logic and maintain references to all the components they manage. They may also control component lifecycle (creation and destruction). When a notification arrives, the concrete mediator identifies the sender, determines which other components should respond, and invokes the appropriate methods on them.

4. **Component-Mediator Interaction** -- When something noteworthy occurs in or to a component, it sends a notification to the mediator. The mediator determines the appropriate response and triggers actions on other components. From any individual component's perspective, the mediator is a black box: the sender does not know who will handle its notification, and recipients do not know who originated the event.

## Pseudocode

This example applies the Mediator pattern to an authentication dialog containing buttons, checkboxes, and text fields. The dialog itself acts as the mediator, centralizing all inter-component coordination.

```
// The mediator interface declares a notification method that
// components use to report events.
interface Mediator is
    method notify(sender: Component, event: string)

// The concrete mediator: an authentication dialog that
// coordinates login/registration form switching and validation.
class AuthenticationDialog implements Mediator is
    private field title: string
    private field loginOrRegisterChkBx: Checkbox
    private field loginUsername, loginPassword: Textbox
    private field registrationUsername, registrationPassword,
                  registrationEmail: Textbox
    private field okBtn, cancelBtn: Button

    constructor AuthenticationDialog() is
        // Instantiate all child components, passing this dialog
        // as the mediator to each constructor.

    // Central event handler: determines what should happen in
    // response to each component event.
    method notify(sender, event) is
        if (sender == loginOrRegisterChkBx and event == "check")
            if (loginOrRegisterChkBx.checked)
                title = "Log in"
                // Show login fields, hide registration fields.
            else
                title = "Register"
                // Show registration fields, hide login fields.

        if (sender == okBtn and event == "click")
            if (loginOrRegisterChkBx.checked)
                // Attempt login with provided credentials.
                if (!found)
                    // Display error message above login fields.
            else
                // Create new account from registration fields.
                // Auto-login the new user.

// Base component class: stores the mediator reference and
// forwards UI events as notifications.
class Component is
    field dialog: Mediator

    constructor Component(dialog) is
        this.dialog = dialog

    method click() is
        dialog.notify(this, "click")

    method keypress() is
        dialog.notify(this, "keypress")

// Concrete components communicate only through the mediator.
class Button extends Component is
    // ...

class Textbox extends Component is
    // ...

class Checkbox extends Component is
    method check() is
        dialog.notify(this, "check")
    // ...
```

## Applicability

- **Tightly coupled classes that resist change.** When modifying one class forces changes in several others, the Mediator can absorb the inter-class dependencies, isolating each class from ripple effects.

- **Components that cannot be reused independently.** If a component carries too many dependencies on sibling components, wrapping the coordination logic in a mediator frees the component to be reused in entirely different contexts by supplying a different mediator.

- **Proliferation of component subclasses.** When you find yourself creating numerous subclasses solely to reuse basic behaviors in different interaction contexts, a mediator can encode those interaction differences without requiring subclass variants of the components.

## How to Implement

1. Identify the group of tightly coupled classes that would benefit from greater independence. Look for clusters where many classes reference each other bidirectionally.

2. Define the mediator interface. In most situations, a single notification method accepting a sender reference and an event descriptor is sufficient. This interface is essential for reusability: as long as components interact through it, they can be paired with any compatible mediator.

3. Implement the concrete mediator class. Store references to all managed components. Consider whether the mediator should also be responsible for creating and destroying components (making it resemble a factory or facade).

4. Ensure each component stores a reference to the mediator, typically injected via the constructor.

5. Refactor component code so that all inter-component communication routes through the mediator's notification method. Move any logic that previously involved calling methods on sibling components into the mediator class, triggered by the corresponding notification.

## Pros and Cons

### Pros

- Adheres to the Single Responsibility Principle by centralizing inter-component communication in one class, making interaction logic easier to understand and maintain.
- Adheres to the Open/Closed Principle -- new mediators can be introduced without modifying existing components.
- Reduces coupling between components, since they no longer reference each other directly.
- Individual components become independently reusable across different programs and contexts.

### Cons

- The mediator can accumulate excessive responsibility over time, degenerating into a "God Object" that is itself difficult to maintain.

## Relations with Other Patterns

- **Mediator, Chain of Responsibility, Command, and Observer** each offer a different model for connecting senders and receivers. Chain of Responsibility routes requests through a dynamic sequence. Command establishes direct sender-receiver links. Mediator centralizes communication through a hub. Observer enables dynamic publish-subscribe relationships.
- **Mediator vs. Facade:** Both organize collaboration among many classes. Facade provides a simplified interface to a subsystem without adding new behavior; subsystem objects remain free to communicate with each other. Mediator centralizes and controls all communication between components, which become unaware of one another.
- **Mediator vs. Observer:** The boundary between these two is often blurry, and in many cases either pattern could apply. Mediator's goal is to eliminate mutual dependencies by centralizing coordination. Observer's goal is to establish dynamic one-way notification channels. A popular Mediator implementation uses Observer mechanics internally: the mediator acts as a publisher, and components subscribe to its events. When implemented this way, the Mediator closely resembles Observer. However, Mediator can also be implemented by permanently linking all components to a fixed coordinator object, which looks nothing like Observer. Conversely, if every component in a system becomes a publisher allowing dynamic inter-component subscriptions, you have a distributed Observer network rather than a centralized Mediator.
