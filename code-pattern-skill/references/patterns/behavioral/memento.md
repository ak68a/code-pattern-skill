# Memento

**Also known as:** Snapshot
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/memento)

## Intent

Memento is a behavioral pattern that enables capturing and externalizing an object's internal state so that the object can be returned to that state later, all without exposing the details of its implementation.

## Problem

Consider building a text editor that supports rich formatting, inline images, and other complex features. At some point you decide to add undo functionality -- a feature users have come to expect in virtually every application. The straightforward approach is to record the state of all relevant objects before each operation and stash those snapshots in a history store. When the user triggers undo, you pull the most recent snapshot and use it to roll everything back.

The first obstacle is producing those snapshots. You need to read every field in the object and copy its value into storage. But most well-designed objects keep their significant data in private fields. To access them, you would need to relax the object's encapsulation, making fields public or adding getters for everything. This works in the short term but creates long-term fragility: any refactoring of the editor's internal fields forces corresponding changes in every class that reads those fields to create snapshots.

The second obstacle is the snapshot container itself. It needs fields mirroring the editor's state -- text content, cursor coordinates, scroll position, and so on. To allow other objects to write data into the snapshot and read it back, those fields must be accessible. This exposes the editor's internals through a different door: every change to the editor's structure ripples into the snapshot class and all its consumers.

You are caught in a dilemma: either you break encapsulation to make snapshots possible, or you preserve encapsulation and lose the ability to capture state. Both extremes are unacceptable for a maintainable codebase.

## Solution

The root cause of these problems is that external objects are trying to reach into another object's private state. The Memento pattern resolves this by delegating snapshot creation to the object that owns the state -- called the originator. Since the originator has full access to its own private fields, it can produce a complete and accurate snapshot without exposing anything.

The snapshot is stored in a special object called a memento. The memento's contents are off-limits to every other object except the originator that created it. External objects interact with mementos through a narrow interface that may expose metadata (timestamp, operation name) but never the captured state itself.

This restricted access policy allows mementos to be safely stored inside other objects called caretakers. A caretaker manages the history -- typically a stack of mementos that grows each time the originator is about to undergo a state change. Because the caretaker can only interact with the memento through the limited interface, it cannot tamper with or even inspect the stored state. When undo is requested, the caretaker hands the top memento back to the originator, which uses it to restore its own state.

In the text editor example, a history class acts as the caretaker, maintaining a stack of mementos. Before each editing operation, the editor creates a memento capturing its current state. When the user triggers undo, the history pops the latest memento and returns it to the editor, which overwrites its own fields with the saved values.

## Structure

There are three common implementation strategies:

**Nested-class implementation** (supported in C++, C#, Java, and similar languages):

1. **Originator** -- The object whose state needs to be saved and restored. It produces mementos containing copies of its own fields and can consume mementos to revert to a previous state.

2. **Memento** -- A value object capturing a point-in-time snapshot of the originator's state. It is typically immutable, receiving all data through its constructor. Because the memento class is nested inside the originator, the originator can access the memento's private fields, while outside classes cannot.

3. **Caretaker** -- Knows when and why to capture or restore the originator's state. It stores a stack (or other collection) of mementos and manages the undo history. It interacts with mementos only through their public metadata -- never accessing the stored state directly.

**Intermediate-interface implementation** (for languages without nested classes, such as PHP):

1. Caretakers work with mementos through a declared interface that exposes only metadata-related methods.

2. Originators work with the concrete memento class directly, accessing all its fields. The tradeoff is that memento fields must be declared public, relying on convention rather than compiler enforcement to prevent misuse.

**Strict-encapsulation implementation:**

1. Multiple originator and memento types can coexist. Each originator produces its own memento type, and neither exposes state to the outside world.

2. Caretakers are fully decoupled from originators because the restoration method lives in the memento class itself.

3. Each memento holds a reference to its originator and restores that originator's state through designated setter methods, keeping the coupling tight between originator and memento but invisible to the rest of the system.

## Pseudocode

This example pairs the Memento pattern with the Command pattern to implement undo in a text editor. Command objects serve as caretakers: they capture a memento before executing any state-changing operation and use it to roll back the editor when undo is requested.

```
// The originator: a text editor with private state fields.
class Editor is
    private field text, curX, curY, selectionWidth

    method setText(text) is
        this.text = text

    method setCursor(x, y) is
        this.curX = x
        this.curY = y

    method setSelectionWidth(width) is
        this.selectionWidth = width

    // Produce a memento capturing the current state.
    method createSnapshot(): Snapshot is
        return new Snapshot(this, text, curX, curY, selectionWidth)

// The memento: an immutable snapshot of the editor's state.
class Snapshot is
    private field editor: Editor
    private field text, curX, curY, selectionWidth

    constructor Snapshot(editor, text, curX, curY, selectionWidth) is
        this.editor = editor
        this.text = text
        this.curX = curX
        this.curY = curY
        this.selectionWidth = selectionWidth

    // Restore the linked editor to the captured state.
    method restore() is
        editor.setText(text)
        editor.setCursor(curX, curY)
        editor.setSelectionWidth(selectionWidth)

// A command acts as a caretaker, grabbing a snapshot before
// mutating the editor and using it for undo.
class Command is
    private field backup: Snapshot

    method makeBackup() is
        backup = editor.createSnapshot()

    method undo() is
        if (backup != null)
            backup.restore()
    // ...
```

## Applicability

- **Producing state snapshots for undo/redo or transactions.** Whenever you need to capture an object's full state -- including private fields -- so you can restore it later, the Memento pattern is the standard approach. Beyond undo, this is valuable for transactional operations that must roll back on failure.

- **Preserving encapsulation during state capture.** When accessing an object's fields directly (via getters, public fields, or reflection) would break its encapsulation, Memento keeps state capture internal to the object. The originator produces the snapshot itself, and no other object can read or modify the captured data.

## How to Implement

1. Identify which class will be the originator. Determine whether the application uses a single central originator or many smaller ones.

2. Create the memento class with fields mirroring the originator's state.

3. Make the memento immutable. It should accept all state data exactly once through its constructor and expose no setters.

4. If your language supports nested classes, nest the memento inside the originator to enforce access restrictions. Otherwise, extract a narrow interface from the memento class and have all external code reference that interface. The interface may include metadata operations (timestamps, labels) but must not expose the originator's state.

5. Add a method to the originator that creates and returns a memento, passing its current field values to the memento's constructor. The method's return type should be the memento interface (if one was extracted).

6. Add a restoration method to the originator that accepts a memento and overwrites its own fields with the memento's stored values. If you extracted an interface, you will need to downcast to the concrete memento type inside this method.

7. Implement the caretaker -- whether it is a command object, a history manager, or something else. It must know when to request new mementos, how to store them, and when to pass one back to the originator for restoration.

8. Optionally, the link between caretaker and originator can be moved into the memento itself. Each memento stores a reference to its originator and contains the restore method. This is natural when the memento is nested inside the originator or when the originator provides sufficient setters for state injection.

## Pros and Cons

### Pros

- State snapshots can be created without breaking the originator's encapsulation.
- The originator's code is simplified because the caretaker takes on the responsibility of maintaining history.

### Cons

- Frequent memento creation can consume significant memory, especially for objects with large state.
- Caretakers must be aware of the originator's lifecycle so they can discard obsolete mementos and avoid memory leaks.
- In dynamic languages (PHP, Python, JavaScript), there is no compiler-enforced guarantee that the memento's internal state will remain untouched by external code.

## Relations with Other Patterns

- **Memento + Command** is the classic undo architecture. Commands execute operations on a target object, and Mementos preserve the target's state just before each command runs. Undo simply restores the most recent memento.
- **Memento + Iterator:** A memento can capture the current position of an iterator, allowing you to bookmark a spot in a traversal and return to it later if needed.
- **Prototype as an alternative to Memento:** When the object whose state you want to save is simple and has no complex external references (or those references are easy to re-establish), cloning via the Prototype pattern can be a lighter-weight alternative to full Memento infrastructure.
