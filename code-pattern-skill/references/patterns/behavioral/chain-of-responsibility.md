# Chain of Responsibility

**Also known as:** CoR, Chain of Command
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/chain-of-responsibility)

## Intent

Chain of Responsibility is a behavioral pattern that allows a request to be forwarded through a sequence of processing objects. Each object in the sequence independently decides whether to handle the request itself or delegate it to the next object in line.

## Problem

Consider building an online ordering platform where access control is essential. Initially, you need to verify that users are authenticated before they can place orders, and administrators should have unrestricted access to all orders. These checks naturally follow a sequential flow -- if authentication fails, there is no point running authorization checks.

Over time, additional requirements creep in. A colleague points out that raw input data should be sanitized before reaching the order processing logic. Then a security audit reveals that brute-force login attempts need to be blocked, so you add rate-limiting logic that tracks failed attempts by IP address. Later, a performance optimization introduces caching: repeated requests with identical payloads should return cached results instead of hitting the backend again.

Each new check increases the complexity of what was originally straightforward validation code. The sequential checks become deeply intertwined -- modifying one check risks breaking another. Worse, when you try to reuse some of these checks in other parts of the system (protecting a reporting module, for instance), you discover that the checks are tightly coupled. You either duplicate code or accept unwanted dependencies. The codebase becomes fragile, difficult to understand, and expensive to maintain.

## Solution

The core idea is to extract each validation or processing step into its own standalone object, called a handler. Each handler exposes a uniform method for processing requests. Handlers are then linked together to form a chain: every handler holds a reference to the next handler in the sequence. When a request arrives, the first handler either processes it or forwards it to the next handler. This continues until the request has been fully processed or reaches the end of the chain.

A critical aspect of this pattern is that any handler may choose to halt propagation. If a handler determines that the request should not proceed further (for example, authentication failed), it simply stops forwarding. This means only one handler may ultimately process the request, or all handlers may contribute partial processing in sequence.

There are two common variants. In the first, every handler performs its own logic and then forwards the request onward (a pipeline model). In the second -- more canonical -- variant, each handler checks whether it is the right one to process the request. If it can handle the request, it does so and stops the chain; otherwise it passes the request along. This second variant is especially common in GUI event bubbling, where an event propagates upward through nested UI containers until a component capable of handling it is found.

To make this work cleanly, all handlers must share the same interface. Concrete handlers only need to know that the next handler in the chain supports the same `execute` method. This allows chains to be assembled dynamically at runtime using any combination of handler implementations, without coupling client code to specific handler classes.

## Real-World Analogy

Think about calling a tech support hotline. First you reach an automated system that offers scripted solutions to common problems -- none of which apply to your situation. Eventually the system routes you to a live support representative, who reads from a troubleshooting manual but cannot address your specific issue. Finally, you are escalated to a specialist engineer who actually has the expertise to solve your problem. Each tier in this support hierarchy represents a handler: the request (your problem) travels through the chain until it reaches someone capable of resolving it.

## Structure

1. **Handler** -- Declares the shared interface for all handlers in the chain. Typically includes a single method for processing requests. May also declare a method for designating the next handler.

2. **Base Handler** -- An optional abstract class containing shared boilerplate logic. It usually stores a reference to the successor handler and provides a default implementation of the handling method that simply forwards the request to the next handler (if one exists). Concrete handlers can invoke this default behavior via a call to the parent method.

3. **Concrete Handlers** -- Contain the actual processing logic for specific types of requests. Each concrete handler decides whether to handle the incoming request and whether to forward it to the next handler. These handlers are generally self-contained and accept all required configuration through their constructor, making them effectively immutable.

4. **Client** -- Constructs the chain by linking handlers together. Chains can be built once at startup or reassembled dynamically. Notably, requests can be sent to any handler in the chain, not necessarily the first one.

## Pseudocode

This example demonstrates the Chain of Responsibility pattern in the context of a GUI help system. The GUI is structured as a tree of components (using the Composite pattern), and each element is linked to its parent container. When a user presses F1 over any element, the help request bubbles upward through the component hierarchy until a component capable of displaying help information is found.

```
// Shared interface for all handlers in the chain.
interface ComponentWithContextualHelp is
    method showHelp()

// Base class for leaf components.
abstract class Component implements ComponentWithContextualHelp is
    field tooltipText: string

    // The parent container serves as the next link in the chain.
    protected field container: Container

    // Display a tooltip if help text exists; otherwise, delegate
    // to the parent container.
    method showHelp() is
        if (tooltipText != null)
            // Render the tooltip on screen.
        else
            container.showHelp()

// Containers hold child components and inherit the default
// showHelp behavior from Component.
abstract class Container extends Component is
    protected field children: array of Component

    method add(child) is
        children.add(child)
        child.container = this

// A simple leaf component that relies on the default behavior.
class Button extends Component is
    // ...

// A panel can override help behavior to show a modal dialog
// with detailed help text. If no help text is set, it falls
// back to the default chain behavior.
class Panel extends Container is
    field modalHelpText: string

    method showHelp() is
        if (modalHelpText != null)
            // Display a modal window with the help content.
        else
            super.showHelp()

// The top-level dialog can open a wiki page for help. If no
// URL is configured, it delegates upward.
class Dialog extends Container is
    field wikiPageURL: string

    method showHelp() is
        if (wikiPageURL != null)
            // Launch the wiki help page in a browser.
        else
            super.showHelp()

// Client code that assembles the UI and triggers the chain.
class Application is
    method createUI() is
        dialog = new Dialog("Budget Reports")
        dialog.wikiPageURL = "http://..."
        panel = new Panel(0, 0, 400, 800)
        panel.modalHelpText = "This panel does..."
        ok = new Button(250, 760, 50, 20, "OK")
        ok.tooltipText = "This is an OK button that..."
        cancel = new Button(320, 760, 50, 20, "Cancel")
        // ...
        panel.add(ok)
        panel.add(cancel)
        dialog.add(panel)

    method onF1KeyPress() is
        component = this.getComponentAtMouseCoords()
        component.showHelp()
```

## Applicability

- **Unknown request types at compile time.** Use this pattern when your application must handle diverse request types whose exact nature and ordering are not known in advance. By chaining handlers together, each one gets the opportunity to inspect and optionally process the request.

- **Guaranteed ordering of processing steps.** When handlers must execute in a specific sequence, the chain structure lets you enforce the desired order by controlling how handlers are linked.

- **Dynamic reconfiguration.** When the set of active handlers or their execution order needs to change at runtime, setter methods on handlers allow you to insert, remove, or reorder links in the chain without modifying client code.

## How to Implement

1. Define the handler interface with a method signature for processing requests. Consider converting the request into a dedicated object to maximize flexibility when passing data to the handling method.

2. Create an abstract base handler class that implements the interface. Include a field for the next handler reference. Provide a default handling method that forwards the request to the successor. If immutability is desired, accept the successor through the constructor; otherwise, expose a setter for runtime chain modification.

3. Build concrete handler subclasses one at a time. Each handler must decide two things upon receiving a request: (a) whether it will process the request, and (b) whether it will forward the request to the next handler.

4. The client assembles the chain either directly or through factory classes that build chains based on configuration or environment settings.

5. The client can dispatch a request to any handler in the chain -- it does not have to target the first handler. The request propagates until a handler stops it or the chain is exhausted.

6. Account for edge cases inherent in dynamic chains: the chain might contain only a single handler; some requests may be intercepted before reaching the end; and some requests may traverse the entire chain without being handled.

## Pros and Cons

### Pros

- You have explicit control over the sequence in which requests are processed.
- Adheres to the Single Responsibility Principle by separating request dispatch from request handling.
- Adheres to the Open/Closed Principle -- new handlers can be introduced without altering existing client code.

### Cons

- There is no guarantee that a request will be handled; it may pass through the entire chain without any handler acting on it.

## Relations with Other Patterns

- **Chain of Responsibility, Command, Mediator, and Observer** all address different strategies for connecting request senders to receivers. Chain of Responsibility forwards a request sequentially through a dynamic list of potential handlers. Command creates a one-way link between sender and receiver. Mediator forces indirect communication through a central hub. Observer enables receivers to dynamically subscribe to notifications.
- **Chain of Responsibility + Composite:** When leaf components receive a request they cannot handle, they can propagate it through their parent containers up to the root of the object tree, naturally forming a chain from the composite structure.
- **Chain of Responsibility handlers can be implemented as Command objects.** This allows executing many different operations against the same request context. Alternatively, the request itself can be a Command, enabling the same operation to run across multiple contexts linked in a chain.
- **Chain of Responsibility vs. Decorator:** Both use recursive composition to pass execution through a series of objects. However, CoR handlers can run arbitrary independent logic and may halt the chain at any point, while Decorators extend behavior without breaking the flow and must remain consistent with the base interface.
