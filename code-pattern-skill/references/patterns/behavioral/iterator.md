# Iterator

**Also known as:** Cursor
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/iterator)

## Intent

Iterator is a behavioral pattern that provides a uniform way to sequentially access the elements of a collection without exposing the collection's internal data structure -- whether it is a list, stack, tree, graph, or any other form.

## Problem

Collections are among the most fundamental constructs in programming. At their core, they are simply containers holding groups of objects. Most collections use straightforward list-based storage, but others rely on stacks, trees, graphs, or more exotic structures.

Regardless of how a collection is organized internally, consumers need a way to access its elements one at a time without revisiting the same element. For a flat list, sequential iteration is trivial -- a simple loop suffices. But what about a tree? On one occasion you might need depth-first traversal, another time breadth-first, and perhaps later random-access to arbitrary nodes.

Embedding traversal algorithms directly into the collection class blurs its core responsibility, which should be efficient storage and retrieval. As traversal strategies multiply, the collection class swells with code that has nothing to do with data management. Furthermore, some traversal strategies are application-specific and have no business living in a general-purpose collection library.

Meanwhile, client code that must work with multiple collection types faces a different problem: each collection exposes its own iteration API. The client becomes coupled to specific collection implementations, making it expensive to switch data structures or support new ones.

## Solution

The Iterator pattern solves these problems by extracting traversal logic into a separate object called an iterator. The iterator encapsulates all traversal state -- the current position, the number of remaining elements, and any algorithm-specific bookkeeping. This means multiple iterators can traverse the same collection concurrently without interfering with each other.

An iterator typically provides a primary method for fetching the next element. The client calls this method repeatedly until it signals that no more elements remain. Because the traversal state is encapsulated in the iterator object, different iterators can implement entirely different traversal strategies (depth-first, breadth-first, filtered, sorted) while presenting the same interface to the client.

All iterators implement a common interface. This decouples client code from specific collection types and traversal algorithms. If you need a new way to walk a collection, you create a new iterator class -- the collection and client code remain unchanged.

## Real-World Analogy

Imagine visiting a city like Rome with the goal of seeing all the major landmarks. You have several options: wander randomly and hope for the best; use a smartphone navigation app that plots an efficient route; or hire a local guide who customizes the tour to your interests and tells stories along the way. Each of these approaches -- random exploration, algorithmic routing, expert-guided tour -- represents a different iterator over the same collection of tourist attractions. The collection (the city) stays the same; only the traversal strategy changes.

## Structure

1. **Iterator Interface** -- Declares the operations needed for traversal: retrieving the next element, checking whether more elements exist, resetting to the beginning, and optionally accessing the current position.

2. **Concrete Iterators** -- Implement a specific traversal algorithm for a given collection type. Each concrete iterator independently tracks its own traversal progress, which enables multiple iterators to walk the same collection simultaneously without conflict.

3. **Collection Interface (Iterable)** -- Declares one or more factory methods that produce iterators. The return type is the iterator interface, allowing concrete collections to return different iterator implementations as needed.

4. **Concrete Collections** -- Return fresh instances of the appropriate concrete iterator whenever a client requests one. The rest of the collection's data-management code lives in this same class.

5. **Client** -- Interacts with collections and iterators exclusively through their interfaces, remaining decoupled from concrete implementations. Clients typically obtain iterators from collections via factory methods, though in some scenarios a client may instantiate a custom iterator directly.

## Pseudocode

This example uses the Iterator pattern to traverse a social network's user graph. The collection represents a social network (e.g., Facebook), and iterators provide different views of a user's connections -- friends, coworkers, and so on.

```
// The collection interface exposes factory methods for creating
// different kinds of iterators.
interface SocialNetwork is
    method createFriendsIterator(profileId): ProfileIterator
    method createCoworkersIterator(profileId): ProfileIterator

// A concrete collection for a specific social platform.
class Facebook implements SocialNetwork is
    // ... data access and storage logic ...

    method createFriendsIterator(profileId) is
        return new FacebookIterator(this, profileId, "friends")

    method createCoworkersIterator(profileId) is
        return new FacebookIterator(this, profileId, "coworkers")

// The shared iterator interface.
interface ProfileIterator is
    method getNext(): Profile
    method hasMore(): bool

// A concrete iterator that lazily fetches profiles from the
// social network's API and caches them locally.
class FacebookIterator implements ProfileIterator is
    private field facebook: Facebook
    private field profileId, type: string
    private field currentPosition
    private field cache: array of Profile

    constructor FacebookIterator(facebook, profileId, type) is
        this.facebook = facebook
        this.profileId = profileId
        this.type = type

    private method lazyInit() is
        if (cache == null)
            cache = facebook.socialGraphRequest(profileId, type)

    method getNext() is
        if (hasMore())
            result = cache[currentPosition]
            currentPosition++
            return result

    method hasMore() is
        lazyInit()
        return currentPosition < cache.length

// Client code that consumes iterators without knowing anything
// about the underlying collection or network API.
class SocialSpammer is
    method send(iterator: ProfileIterator, message: string) is
        while (iterator.hasMore())
            profile = iterator.getNext()
            System.sendEmail(profile.getEmail(), message)

// Application wiring: selects the social network, creates
// iterators, and passes them to client code.
class Application is
    field network: SocialNetwork
    field spammer: SocialSpammer

    method config() is
        if working with Facebook
            this.network = new Facebook()
        if working with LinkedIn
            this.network = new LinkedIn()
        this.spammer = new SocialSpammer()

    method sendSpamToFriends(profile) is
        iterator = network.createFriendsIterator(profile.getId())
        spammer.send(iterator, "Very important message")

    method sendSpamToCoworkers(profile) is
        iterator = network.createCoworkersIterator(profile.getId())
        spammer.send(iterator, "Very important message")
```

## Applicability

- **Hiding structural complexity.** When a collection's internal representation is complex (trees, graphs, multi-level indexes), an iterator shields clients from that complexity by offering a simple sequential access interface. This also protects the collection from accidental or malicious misuse.

- **Eliminating duplicated traversal code.** Non-trivial iteration logic tends to be bulky. Scattering it across business logic methods obscures intent and harms maintainability. Centralizing traversal in dedicated iterator classes keeps application code focused and clean.

- **Supporting heterogeneous or unknown collection types.** When your code must work with various data structures -- or with structures determined at runtime -- programming against the iterator and collection interfaces ensures that new collection types and traversal strategies integrate seamlessly.

## How to Implement

1. Define the iterator interface with at least a `getNext` method. Consider adding `hasMore`, `reset`, and `currentPosition` methods for convenience.

2. Define the collection interface with a factory method that returns iterators typed to the iterator interface. Add additional factory methods if multiple traversal strategies are needed.

3. Implement concrete iterator classes for each collection you want to make traversable. Each iterator must hold a reference to its collection (established via the constructor) and independently track its own traversal state.

4. Implement the collection interface in your collection classes. The factory method should instantiate the appropriate concrete iterator, passing `this` to the iterator's constructor to establish the link.

5. Refactor client code to use iterators instead of directly accessing collection internals. Clients should obtain a new iterator object whenever they need to traverse the collection.

## Pros and Cons

### Pros

- Adheres to the Single Responsibility Principle by separating traversal algorithms from collection storage logic.
- Adheres to the Open/Closed Principle -- new collections and iterators can be added without modifying existing code.
- Multiple iterators can traverse the same collection concurrently, since each encapsulates its own state.
- Iteration can be paused and resumed at will, since state is preserved in the iterator object.

### Cons

- For applications that only work with simple list-based collections, introducing iterators may be unnecessary overhead.
- For some specialized collections, using an iterator can be less performant than direct element access.

## Relations with Other Patterns

- **Iterator + Composite:** Iterators are a natural fit for traversing Composite tree structures, visiting nodes without exposing the tree's recursive internals.
- **Iterator + Factory Method:** Collection subclasses can use Factory Method to return different iterator types appropriate to the specific collection variant.
- **Iterator + Memento:** Memento can capture an iterator's current state, allowing you to bookmark a position in a traversal and return to it later.
- **Iterator + Visitor:** Visitor can be combined with Iterator to perform operations on each element of a complex structure as the iterator walks through it, even when elements belong to different classes.
