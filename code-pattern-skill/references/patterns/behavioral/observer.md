# Observer

**Also known as:** Event-Subscriber, Listener
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/observer)

## Intent

The Observer pattern establishes a one-to-many dependency between objects so that when one object undergoes a state change, all of its dependents are automatically informed and updated. It provides a subscription-based mechanism for broadcasting notifications from a single source to an arbitrary number of interested parties.

## Problem

Consider a scenario with two collaborating entities: a `Customer` and a `Store`. The customer wants to know the moment a specific product -- say, the latest smartphone model -- becomes available at the store.

One approach is for the customer to repeatedly check the store for availability. This polling strategy wastes the customer's time on countless fruitless visits while the product remains out of stock.

The alternative is for the store to blast out notifications to every customer whenever any new product arrives. This saves interested customers from making wasted trips, but it annoys the majority of customers who have no interest in that particular product -- effectively turning the store into a spammer.

We face a fundamental tension: either the consumer wastes effort polling, or the producer wastes resources broadcasting to uninterested parties. What we need is a targeted notification system where only genuinely interested parties receive updates.

## Solution

The pattern introduces two roles: the **publisher** (the object whose state is worth watching) and **subscribers** (the objects that care about those changes).

The core idea is to embed a subscription infrastructure within the publisher. This infrastructure has two parts: (1) a collection that holds references to all currently registered subscriber objects, and (2) public methods that let subscribers register themselves with or remove themselves from that collection.

Whenever something noteworthy happens inside the publisher, it iterates through its subscriber list and invokes a designated notification method on each subscriber.

To keep the system flexible, all subscribers conform to a shared interface. The publisher interacts with subscribers exclusively through this interface, which means it never needs to know the concrete types of its subscribers. This decoupling allows new subscriber types to be added without modifying the publisher.

For even greater flexibility, publishers themselves can share a common interface that exposes only the subscription management methods. This lets subscribers attach to any publisher without being coupled to specific publisher classes.

## Real-World Analogy

Think about a magazine subscription service. Once you subscribe, you stop needing to visit the newsstand to check for the latest issue. The publisher tracks who has subscribed and delivers each new issue directly to those subscribers' mailboxes. If a subscriber no longer wants the magazine, they simply cancel, and the publisher removes them from the mailing list.

## Structure

1. **Publisher** -- The object that produces events of interest. It holds the subscription infrastructure: a data structure to track current subscribers and methods to add or remove them. When its state changes or it performs certain actions, it walks the subscriber list and triggers notifications.

2. **Notification Dispatch** -- When an event fires, the publisher iterates over its registered subscribers and calls the notification method defined by the subscriber interface on each one.

3. **Subscriber Interface** -- Declares the contract that all subscribers must fulfill. Typically this is a single `update` method, possibly accepting parameters so the publisher can pass along event-specific details.

4. **Concrete Subscribers** -- Individual classes that react to publisher notifications in their own way. Every concrete subscriber implements the shared subscriber interface, ensuring the publisher remains decoupled from specific subscriber implementations.

5. **Contextual Data** -- Subscribers frequently need additional context to respond meaningfully to a notification. Publishers can supply this by passing event data as arguments to the notification method, or by passing a self-reference so the subscriber can pull whatever data it needs.

6. **Client** -- Responsible for instantiating publishers and subscribers, then wiring them together by registering subscribers with the appropriate publishers.

## Pseudocode

This example demonstrates how an Observer-based event system lets a text editor notify auxiliary services (logging, email alerts) about file operations without the editor knowing anything about those services.

The editor does not manage the subscription list directly. Instead, it delegates that responsibility to a dedicated `EventManager` helper object, which could be reused as a centralized event dispatcher across the application.

```
// EventManager handles subscription bookkeeping and notification dispatch.
class EventManager is
    private field listeners: hash map of event types to listener lists

    method subscribe(eventType, listener) is
        listeners.add(eventType, listener)

    method unsubscribe(eventType, listener) is
        listeners.remove(eventType, listener)

    method notify(eventType, data) is
        foreach (listener in listeners.of(eventType)) do
            listener.update(data)

// The Editor is the concrete publisher. It uses composition
// rather than inheritance to gain event-publishing capabilities.
class Editor is
    public field events: EventManager
    private field file: File

    constructor Editor() is
        events = new EventManager()

    method openFile(path) is
        this.file = new File(path)
        events.notify("open", file.name)

    method saveFile() is
        file.write()
        events.notify("save", file.name)

// The subscriber contract. In languages with first-class functions
// this could be replaced by a simple callback signature.
interface EventListener is
    method update(filename)

// A subscriber that writes to a log file when notified.
class LoggingListener implements EventListener is
    private field log: File
    private field message: string

    constructor LoggingListener(logFilename, message) is
        this.log = new File(logFilename)
        this.message = message

    method update(filename) is
        log.write(replace('%s', filename, message))

// A subscriber that sends an email alert when notified.
class EmailAlertsListener implements EventListener is
    private field email: string
    private field message: string

    constructor EmailAlertsListener(email, message) is
        this.email = email
        this.message = message

    method update(filename) is
        system.email(email, replace('%s', filename, message))

// Client code wires publishers and subscribers together at startup.
class Application is
    method config() is
        editor = new Editor()

        logger = new LoggingListener(
            "/path/to/log.txt",
            "Someone opened the file: %s")
        editor.events.subscribe("open", logger)

        emailAlerts = new EmailAlertsListener(
            "admin@example.com",
            "Someone changed the file: %s")
        editor.events.subscribe("save", emailAlerts)
```

## Applicability

- **Unknown or dynamic set of dependents.** Use Observer when a change in one object must propagate to other objects, but you cannot know at compile time which objects those will be, or the set changes at runtime. This is especially common in GUI frameworks -- for example, allowing client code to attach custom handlers to button clicks.

- **Temporary observation.** Use Observer when certain objects need to watch others only for a limited duration or under specific conditions. Because the subscription list is dynamic, subscribers can join and leave at any point during execution.

## How to Implement

1. Examine your domain and separate it into two concerns: the core state or functionality (which becomes the publisher) and the reactions to state changes (which become subscribers).

2. Define the subscriber interface with at least one `update` method.

3. Define the publisher interface with `subscribe` and `unsubscribe` methods. The publisher should reference subscribers only through the subscriber interface.

4. Decide where the subscription list and management logic live. Typically you create an abstract base class (or a helper component) that all publishers share. If you are retrofitting the pattern onto an existing class hierarchy, composition (embedding a helper object) is often simpler than inheritance.

5. Build your concrete publisher classes. Whenever a significant state change occurs, the publisher should iterate over its subscribers and call `update` on each.

6. Implement the `update` method in each concrete subscriber. Most subscribers will need contextual data about the event. This can be delivered as parameters to `update`, or the publisher can pass a self-reference so the subscriber can query it directly. A third option is to wire the publisher into the subscriber at construction time, though this reduces flexibility.

7. In the client, instantiate the required subscribers and register them with the appropriate publishers.

## Pros and Cons

### Pros

- Satisfies the Open/Closed Principle: new subscriber types can be introduced without touching the publisher, and new publisher types can be added without touching subscribers (provided a common publisher interface exists).
- Relationships between objects can be formed and dissolved at runtime, giving the system high flexibility.

### Cons

- The order in which subscribers receive notifications is generally unpredictable.
- If subscribers hold references to publishers (or vice versa), careless management can lead to memory leaks or stale references.

## Relations with Other Patterns

- **Chain of Responsibility, Command, Mediator, and Observer** all address how senders and receivers of requests are connected, but in distinct ways:
  - Chain of Responsibility forwards a request along a dynamic chain until one handler processes it.
  - Command creates a unidirectional, reified link between a sender and a receiver.
  - Mediator removes direct links between communicating objects, routing everything through a central hub.
  - Observer lets receivers dynamically opt in to or out of receiving messages from a sender.
- **Mediator vs. Observer** can be confusing because a common Mediator implementation uses Observer internally -- the mediator acts as a publisher and the components act as subscribers. However, Mediator's goal is to eliminate mutual dependencies among peer components by centralizing communication, whereas Observer's goal is to set up dynamic one-directional notification channels. You can also implement Mediator without any Observer traits (e.g., by permanently linking components to a mediator), confirming they are separate concepts despite overlapping implementations.
