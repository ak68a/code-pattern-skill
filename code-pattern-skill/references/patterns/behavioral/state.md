# State

**Also known as:** Objects for States
**Category:** Behavioral
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/state)

## Intent

The State pattern allows an object to change its behavior dynamically when its internal state shifts, giving the impression that the object has morphed into an instance of a different class. It encapsulates state-dependent logic into discrete state objects and delegates behavior to whichever state object is currently active.

## Problem

The State pattern is intimately connected to the concept of a finite-state machine (FSM). At any point in time, a program exists in one of a limited number of distinct states. While in a particular state, the program responds to inputs differently than it would in other states, and it can transition between states according to predefined rules. The set of valid transitions is also finite and fixed.

This idea maps naturally onto objects. Consider a `Document` class that can exist in one of three modes: `Draft`, `Moderation`, or `Published`. The behavior of a `publish` operation varies by mode:

- In `Draft` mode, calling `publish` moves the document into `Moderation`.
- In `Moderation` mode, calling `publish` makes the document public, but only when the current user has administrator privileges.
- In `Published` mode, calling `publish` is a no-op.

The naive implementation uses conditional logic -- `if`/`switch` statements that branch on a state field -- scattered throughout every method that has state-dependent behavior. This approach starts out manageable but deteriorates rapidly as new states and new state-sensitive methods are added. Every new state means another branch in every conditional, and every new method means another conditional block. The resulting code becomes a maintenance nightmare: a single tweak to one transition rule requires hunting through and modifying conditionals in multiple places, with a high risk of introducing bugs.

The problem compounds over a project's lifetime. At design time you rarely anticipate every possible state, so the codebase accumulates more conditionals organically, turning a clean class into a bloated, fragile mess.

## Solution

The State pattern proposes creating a separate class for each possible state and moving all state-specific behavior into those classes.

The original object, known as the **context**, no longer implements state-dependent logic itself. Instead, it holds a reference to one of the state objects -- whichever represents its current state -- and forwards all state-related work to that object.

To move the context into a different state, you swap out the active state object for a different one. This works seamlessly because every state class conforms to the same interface, and the context interacts with state objects solely through that interface.

This architecture resembles the Strategy pattern, but with a key distinction: in the State pattern, individual state objects are aware of one another and can autonomously trigger transitions from one state to the next. Strategies, by contrast, are generally oblivious to each other's existence.

## Real-World Analogy

Consider the buttons on a smartphone. Their behavior depends entirely on the phone's current state:

- When the phone is unlocked, pressing buttons triggers the expected functions -- launching apps, adjusting volume, and so on.
- When the phone is locked, any button press simply brings up the lock screen.
- When the battery is critically low, any button press shows a "please charge" indicator.

The same physical buttons produce completely different outcomes based on which "state" the device is in.

## Structure

1. **Context** -- Maintains a reference to a concrete state object that represents the current state. The context communicates with this object exclusively through the state interface and provides a public method (setter) that allows the active state to be replaced.

2. **State Interface** -- Declares the methods that encapsulate state-specific behavior. These methods should be meaningful across all concrete states; avoid including methods that would be irrelevant in certain states.

3. **Concrete States** -- Each one provides its own implementation of the state-specific methods. To eliminate redundancy when multiple states share similar logic, you can introduce intermediate abstract classes that capture the common behavior.

   Concrete state objects may hold a back-reference to the context. Through this reference, a state can read information from the context and can initiate state transitions by swapping in a new state object.

4. **State Transitions** -- Both the context and the concrete state objects can trigger transitions. A transition is performed by replacing the context's current state object with a new one.

## Pseudocode

This example shows how the State pattern lets a media player's controls behave differently depending on the current playback state. The player object always delegates to its active state object, which determines the actual response to user input.

```
// The AudioPlayer is the context. It keeps a reference to a state
// object and delegates user interactions to that object.
class AudioPlayer is
    field state: State
    field UI, volume, playlist, currentSong

    constructor AudioPlayer() is
        this.state = new ReadyState(this)

        // Wire up UI controls to delegate to the current state.
        UI = new UserInterface()
        UI.lockButton.onClick(this.clickLock)
        UI.playButton.onClick(this.clickPlay)
        UI.nextButton.onClick(this.clickNext)
        UI.prevButton.onClick(this.clickPrevious)

    // External code can force a state change through this method.
    method changeState(state: State) is
        this.state = state

    // Each UI action is forwarded to the active state.
    method clickLock() is
        state.clickLock()
    method clickPlay() is
        state.clickPlay()
    method clickNext() is
        state.clickNext()
    method clickPrevious() is
        state.clickPrevious()

    // Service methods the states can call on the context.
    method startPlayback() is
        // ...
    method stopPlayback() is
        // ...
    method nextSong() is
        // ...
    method previousSong() is
        // ...
    method fastForward(time) is
        // ...
    method rewind(time) is
        // ...

// The abstract state base class. It holds a back-reference to the
// context so that concrete states can trigger transitions.
abstract class State is
    protected field player: AudioPlayer

    constructor State(player) is
        this.player = player

    abstract method clickLock()
    abstract method clickPlay()
    abstract method clickNext()
    abstract method clickPrevious()

// When locked, most controls are disabled.
class LockedState extends State is
    method clickLock() is
        if (player.playing)
            player.changeState(new PlayingState(player))
        else
            player.changeState(new ReadyState(player))

    method clickPlay() is
        // Do nothing -- controls are locked.

    method clickNext() is
        // Do nothing -- controls are locked.

    method clickPrevious() is
        // Do nothing -- controls are locked.

// Ready state: the player is idle and awaiting a command.
class ReadyState extends State is
    method clickLock() is
        player.changeState(new LockedState(player))

    method clickPlay() is
        player.startPlayback()
        player.changeState(new PlayingState(player))

    method clickNext() is
        player.nextSong()

    method clickPrevious() is
        player.previousSong()

// Playing state: music is actively playing.
class PlayingState extends State is
    method clickLock() is
        player.changeState(new LockedState(player))

    method clickPlay() is
        player.stopPlayback()
        player.changeState(new ReadyState(player))

    method clickNext() is
        if (event.doubleclick)
            player.nextSong()
        else
            player.fastForward(5)

    method clickPrevious() is
        if (event.doubleclick)
            player.previousSong()
        else
            player.rewind(5)
```

## Applicability

- **Behavior varies dramatically by state.** Use State when an object acts differently depending on its current state, the number of possible states is large, and the state-specific logic is subject to frequent change. Encapsulating each state in its own class lets you add or revise states independently, keeping maintenance costs low.

- **Conditionals are taking over.** Use State when a class is cluttered with large conditionals that select different behaviors based on field values. The pattern extracts each conditional branch into a dedicated state class, and lets you clean up temporary fields and helper methods that only exist to support specific states.

- **Duplicate code across states.** Use State when you find repetitive code spread across multiple branches of a condition-driven state machine. Organizing states into a class hierarchy lets you factor shared logic into abstract base classes, eliminating duplication.

## How to Implement

1. Identify which class will serve as the context. It might be an existing class that already contains state-dependent code, or a new class if state logic is currently scattered across several classes.

2. Define the state interface. It may mirror every method on the context, but restrict it to only those methods whose behavior actually varies by state.

3. For each distinct state, create a concrete class implementing the state interface. Extract all state-specific code from the context into the matching state class. During this migration, you may find dependencies on private context members. Possible workarounds include:
   - Making the needed fields or methods public.
   - Extracting the behavior into a public context method and calling it from the state.
   - Nesting the state classes inside the context class (if the language supports it).

4. Add a state-interface-typed field to the context, along with a public setter for replacing the current state.

5. Revisit each method in the context and replace conditional state logic with calls to the corresponding method on the active state object.

6. To transition between states, instantiate the appropriate state class and hand it to the context's setter. This can happen inside the context, inside a state object, or from the client -- but note that wherever you instantiate a concrete state, that location becomes coupled to that state class.

## Pros and Cons

### Pros

- Upholds the Single Responsibility Principle by isolating the logic for each state into its own class.
- Upholds the Open/Closed Principle: new states can be introduced without modifying existing state classes or the context.
- Eliminates unwieldy conditional blocks from the context, making the code far easier to read and maintain.

### Cons

- If the state machine is small and rarely changes, applying the pattern can introduce unnecessary complexity with extra classes and indirection.

## Relations with Other Patterns

- **Bridge, State, Strategy (and to a lesser extent Adapter)** share a similar structural skeleton -- all rely on composition, delegating work to a collaborator object. The difference lies in the problems they solve. A pattern is not merely a code structure; it also communicates intent.
- **State can be viewed as an extension of Strategy.** Both delegate behavior to helper objects via composition. The critical difference is that Strategy objects are fully independent and unaware of each other, whereas State objects know about sibling states and can autonomously drive transitions within the context.
