# Command

**Also known as:** Action, Transaction
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/command)

## Intent

Command is a behavioral pattern that encapsulates a request as a self-contained object holding all the information needed to perform the action. This encapsulation enables passing requests as method arguments, deferring or queuing execution, and supporting reversible operations.

## Problem

Suppose you are developing a text editor application. You need to build a toolbar containing buttons for various editing operations. You design a clean, reusable `Button` class suitable for both toolbar buttons and dialog buttons. The question arises: where should the click-handling logic live?

The naive approach is to create a subclass of `Button` for every operation -- `CopyButton`, `PasteButton`, `SaveButton`, and so on. This quickly becomes unwieldy. You end up with a vast hierarchy of button subclasses, and any change to the base `Button` class risks cascading breakage across all of them. The GUI layer becomes tightly entangled with business logic.

The situation worsens when the same operation must be accessible from multiple entry points. Copying text, for instance, might be triggered from a toolbar button, a context menu item, or a keyboard shortcut like Ctrl+C. If the copy logic lives inside `CopyButton`, you face a difficult choice: duplicate the logic across menu items and shortcut handlers, or make those components depend on the button class. Both options are poor. Code duplication leads to maintenance nightmares, and cross-component dependencies create fragile coupling.

## Solution

Well-designed software typically separates concerns into layers -- a presentation layer for the UI and a domain layer for business logic. The GUI renders the interface and captures user input; the business layer performs meaningful work. Normally, a GUI object calls a method on a business object to trigger an action. The Command pattern restructures this relationship.

Instead of having GUI elements call business logic directly, you extract each operation into its own command class. This class contains a single execution method and stores all the parameters the operation needs -- including a reference to the business object (the receiver) that will do the actual work. Command objects become the connective tissue between the GUI and the business layer.

All command classes conform to a shared interface, typically with a single parameterless `execute` method. This uniformity means any sender (button, menu item, shortcut handler) can work with any command through the same interface, without knowing the concrete command type. You can even swap commands at runtime to change a sender's behavior dynamically.

Request parameters that would normally be passed as method arguments are instead stored as fields in the command object, initialized through its constructor. This makes commands self-contained: they carry everything needed to perform the operation.

Returning to the text editor example, after applying this pattern you replace the proliferation of button subclasses with a single `Button` class that holds a reference to a command object. Clicking the button executes the command. Different command implementations handle copying, pasting, cutting, and so forth. Menu items, keyboard shortcuts, and toolbar buttons that perform the same operation all reference the same command instance, eliminating code duplication. Commands become a decoupling layer that dramatically reduces dependencies between the GUI and business layers.

## Real-World Analogy

Consider dining at a restaurant. You place your order with a waiter, who writes it down on a slip of paper. The waiter carries the slip to the kitchen and pins it to the order board. When the chef is ready, she reads the slip and prepares the dish accordingly. The paper order is the command: it captures all the details of the request, allows the request to be queued, and decouples the customer (sender) from the chef (receiver). The waiter never needs to understand cooking, and the chef never interacts with diners directly.

## Structure

1. **Sender (Invoker)** -- Responsible for initiating requests. It holds a reference to a command object and triggers it rather than calling business logic directly. The sender does not create commands; it receives them from the client, typically through a constructor or setter.

2. **Command Interface** -- Declares the contract for executing commands, usually a single `execute` method with no parameters.

3. **Concrete Commands** -- Implement specific requests. A concrete command does not typically perform the work itself; instead, it delegates to a receiver object. Parameters needed by the receiver are stored as fields in the command, initialized via the constructor. This keeps command objects immutable and self-sufficient.

4. **Receiver** -- Contains the actual business logic. Nearly any object can serve as a receiver. The command merely orchestrates how a request reaches the receiver; the receiver does the real work.

5. **Client** -- Creates concrete command objects, configures them with receivers and parameters, and associates them with senders. The client is responsible for wiring the entire command infrastructure together.

## Pseudocode

This example shows the Command pattern enabling undo functionality in a text editor. Commands that modify the editor's state create a backup before executing. The application maintains a history stack of executed commands, and undo simply pops the most recent command and restores its backup.

```
// Abstract base for all commands. Stores references to the
// application and editor, and provides backup/undo support.
abstract class Command is
    protected field app: Application
    protected field editor: Editor
    protected field backup: text

    constructor Command(app: Application, editor: Editor) is
        this.app = app
        this.editor = editor

    // Capture the editor's current state for later restoration.
    method saveBackup() is
        backup = editor.text

    // Revert the editor to the saved state.
    method undo() is
        editor.text = backup

    // Subclasses must provide their own execution logic.
    // Returns true if the command altered the editor's state.
    abstract method execute()

// Copies selected text to the clipboard without modifying state.
class CopyCommand extends Command is
    method execute() is
        app.clipboard = editor.getSelection()
        return false

// Cuts selected text: saves a backup, copies to clipboard,
// then removes the selection from the editor.
class CutCommand extends Command is
    method execute() is
        saveBackup()
        app.clipboard = editor.getSelection()
        editor.deleteSelection()
        return true

// Replaces the current selection with clipboard contents.
class PasteCommand extends Command is
    method execute() is
        saveBackup()
        editor.replaceSelection(app.clipboard)
        return true

// Reverses the most recent state-changing command.
class UndoCommand extends Command is
    method execute() is
        app.undo()
        return false

// A simple stack-based history tracker for executed commands.
class CommandHistory is
    private field history: array of Command

    method push(c: Command) is
        // Append the command to the end of the history.

    method pop(): Command is
        // Remove and return the most recent command.

// The editor holds actual text manipulation logic and serves
// as the receiver for all commands.
class Editor is
    field text: string

    method getSelection() is
        // Return the currently selected text.

    method deleteSelection() is
        // Remove the selected text from the document.

    method replaceSelection(text) is
        // Insert text at the current cursor position.

// The application wires commands to UI elements and manages
// the command history for undo support.
class Application is
    field clipboard: string
    field editors: array of Editor
    field activeEditor: Editor
    field history: CommandHistory

    method createUI() is
        copy = function() { executeCommand(
            new CopyCommand(this, activeEditor)) }
        copyButton.setCommand(copy)
        shortcuts.onKeyPress("Ctrl+C", copy)

        cut = function() { executeCommand(
            new CutCommand(this, activeEditor)) }
        cutButton.setCommand(cut)
        shortcuts.onKeyPress("Ctrl+X", cut)

        paste = function() { executeCommand(
            new PasteCommand(this, activeEditor)) }
        pasteButton.setCommand(paste)
        shortcuts.onKeyPress("Ctrl+V", paste)

        undo = function() { executeCommand(
            new UndoCommand(this, activeEditor)) }
        undoButton.setCommand(undo)
        shortcuts.onKeyPress("Ctrl+Z", undo)

    // Run the command and record it in history if it
    // modified the editor's state.
    method executeCommand(command) is
        if (command.execute())
            history.push(command)

    // Pop the last command and reverse its effect.
    method undo() is
        command = history.pop()
        if (command != null)
            command.undo()
```

## Applicability

- **Parameterizing objects with operations.** When you want to configure an object (like a UI element) with an action to perform, wrapping that action in a command lets you assign, swap, and pass operations freely. This is ideal for building configurable menus, toolbars, or workflow engines.

- **Queuing, scheduling, or remote execution.** Because commands are self-contained objects, they can be serialized, stored in databases, transmitted over networks, or placed in queues for deferred processing. This makes the pattern valuable for task schedulers, message brokers, and distributed systems.

- **Implementing reversible operations (undo/redo).** By storing executed commands along with state backups, you can walk backward through the history to undo changes. The command history is essentially a stack of operations. One caveat: state backups can consume significant memory. An alternative is to implement inverse operations, though these can be difficult or impossible for some actions. The Memento pattern can help manage the state-saving aspect.

## How to Implement

1. Define the command interface with a single execution method.

2. Extract each operation into a concrete command class implementing that interface. Each class should store request parameters and a reference to the receiver as fields, all initialized through the constructor.

3. Identify the sender classes (buttons, menu items, schedulers). Add a command field to each sender. Senders should interact with commands exclusively through the command interface.

4. Refactor senders to invoke the command's execute method rather than calling business logic directly.

5. Wire everything together in the client: create receiver objects, construct commands with appropriate receivers and parameters, and assign commands to senders.

## Pros and Cons

### Pros

- Follows the Single Responsibility Principle by separating invocation logic from execution logic.
- Follows the Open/Closed Principle -- new commands can be added without modifying senders or existing commands.
- Undo and redo become straightforward to implement.
- Operations can be deferred, queued, or scheduled for later execution.
- Simple commands can be composed into complex macro-commands.

### Cons

- Adds a layer of indirection between senders and receivers, increasing overall code complexity.

## Relations with Other Patterns

- **Command, Chain of Responsibility, Mediator, and Observer** each provide a different mechanism for connecting senders to receivers. Command establishes a direct one-way link. Chain of Responsibility routes requests through a dynamic sequence. Mediator centralizes communication through an intermediary. Observer uses publish-subscribe for dynamic notifications.
- **Chain of Responsibility handlers can be implemented as Commands**, enabling diverse operations on the same request context. Alternatively, the request itself can be a Command object, allowing the same operation to execute across multiple chain contexts.
- **Command + Memento** is a classic combination for undo. Commands perform operations on a target, while Mementos preserve the target's state immediately before each command executes.
- **Command vs. Strategy:** Both parameterize objects with behavior, but their goals differ. Command converts an operation into an object for deferred execution, queuing, and history tracking. Strategy swaps interchangeable algorithms within a single context.
- **Prototype** can be used to save copies of command objects into a history stack.
- **Visitor** can be seen as an advanced form of Command that executes operations across objects of heterogeneous types.
