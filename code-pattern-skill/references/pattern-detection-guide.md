# Pattern Detection Guide

Practical guide for recognizing when code would benefit from a design pattern. Organized by the **problem you observe in code**, not by pattern name — because you see the problem first, then find the pattern.

---

## 1. Object Creation Problems

### "Constructor is getting out of hand"

**Symptoms:**
- Constructor with 5+ parameters, many optional
- Multiple constructor overloads for different configurations
- Boolean parameters controlling object behavior (`new Report(true, false, true)`)
- Complex initialization logic in the constructor

**Pattern:** **Builder**
- Extract construction into step-by-step builder
- Optional Director class defines common construction sequences
- Each step returns the builder for chaining

### "new ConcreteClass() everywhere"

**Symptoms:**
- Direct instantiation of concrete classes scattered across codebase
- Adding a new type requires changes in many files
- Conditional creation logic (`if type == "a" then new A()`)
- Tests can't substitute mock implementations

**Pattern:** **Factory Method** (simple cases) or **Abstract Factory** (families of related objects)
- Factory Method: subclass decides which object to create
- Abstract Factory: create families of related objects without concrete classes

### "Creating objects that must be consistent with each other"

**Symptoms:**
- Sets of related objects (UI theme components, platform-specific widgets)
- Mixing objects from different families causes bugs
- Conditional logic selecting between product families

**Pattern:** **Abstract Factory**
- Each factory produces a complete, compatible set of products
- Client code works with factories and products through abstract interfaces

### "Expensive initialization, often with slight variations"

**Symptoms:**
- Objects that are expensive to create from scratch
- Many similar objects differing in only a few properties
- Template/preset objects copied and customized

**Pattern:** **Prototype**
- Clone existing objects instead of creating new ones
- Registry of prototypes for common configurations

### "Need exactly one instance"

**Symptoms:**
- Global state that should have a single instance (config, logger, connection pool)
- Multiple instances would cause conflicts or resource waste
- Accessing the shared instance from many places

**Pattern:** **Singleton** (use sparingly)
- Consider whether dependency injection would be better
- Often overused — make sure you truly need global single-instance access

---

## 2. Interface & Integration Problems

### "This library/API doesn't match our interface"

**Symptoms:**
- Wrapper classes translating between interfaces
- Integration code converting data formats
- Can't use a class because its interface doesn't match expectations
- Legacy code that needs to work with a new system

**Pattern:** **Adapter**
- Wraps the incompatible class, translating calls to its interface
- Client code doesn't know it's talking to an adapter

### "Subsystem is too complex for clients"

**Symptoms:**
- Client code calling 5+ classes to accomplish one task
- Complex initialization sequences
- Clients using only a fraction of a library's API
- Need to shield clients from implementation details

**Pattern:** **Facade**
- Provide a simplified interface to the complex subsystem
- Doesn't prevent direct subsystem access when needed

### "Need to control access to an object"

**Symptoms:**
- Lazy loading of expensive resources
- Access control checks before method calls
- Logging/metrics around service calls
- Caching results of expensive operations
- Remote service access needing local representative

**Pattern:** **Proxy**
- Same interface as the real object
- Controls access, adds behavior transparently
- Virtual proxy (lazy init), protection proxy (access control), remote proxy, caching proxy, logging proxy

---

## 3. Structure & Composition Problems

### "Class hierarchy exploding in two dimensions"

**Symptoms:**
- Class names like `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare`
- N x M subclasses for N variants of one dimension and M of another
- Platform-specific code mixed with business logic
- Need to switch one dimension independently

**Pattern:** **Bridge**
- Split into two hierarchies connected by composition
- Abstraction (shape) has-a Implementation (color)
- Extend each dimension independently

### "Tree structure needs uniform treatment"

**Symptoms:**
- Objects organized in a tree (files/folders, UI components, menus)
- Need to treat leaves and containers the same way
- Recursive operations over nested structures
- Client code with special cases for leaf vs. container

**Pattern:** **Composite**
- Common interface for leaves and containers
- Containers delegate to children
- Client doesn't distinguish between simple and complex elements

### "Need to add behavior without subclass explosion"

**Symptoms:**
- Combining behaviors requires combinatorial subclasses
- Need to add/remove features at runtime
- Middleware stacks, pipeline processing
- Classes like `BufferedCompressedEncryptedFileStream`

**Pattern:** **Decorator**
- Wrap objects in decorator layers
- Each decorator adds one concern
- Stack decorators for combined behavior
- Add/remove at runtime

### "Too many similar objects eating memory"

**Symptoms:**
- Thousands or millions of similar objects
- Objects contain lots of duplicate state
- Application crashing or slow due to memory usage
- Can separate shared (intrinsic) from unique (extrinsic) state

**Pattern:** **Flyweight**
- Extract shared state into flyweight objects
- Pass unique state as method parameters
- Factory manages the flyweight pool

---

## 4. Communication & Behavior Problems

### "Massive conditional switching on state/type"

**Symptoms:**
- Large `if/else` or `switch` blocks checking object state or type
- Same state/type checks repeated in multiple methods
- Adding a new state/type requires changes in many places
- Object behaves differently based on a mode or phase

**Pattern:** **State** (if switching on internal state) or **Strategy** (if switching on algorithm variant)
- State: each state becomes a class; context delegates to current state; states can trigger transitions
- Strategy: each algorithm becomes a class; context delegates to selected strategy; client selects strategy

**How to choose:**
- States know about each other and control transitions → **State**
- Algorithms are independent and interchangeable → **Strategy**
- Switching on object type for polymorphic behavior → consider just using polymorphism

### "Same operation from multiple triggers"

**Symptoms:**
- Same action triggered from button, menu, keyboard shortcut, API call
- Need undo/redo capability
- Operations need to be queued, scheduled, or logged
- Need to serialize and replay actions

**Pattern:** **Command**
- Encapsulate each operation as an object
- Invoker triggers commands without knowing what they do
- Store command history for undo/redo

### "Objects too tangled — everyone knows everyone"

**Symptoms:**
- Many classes with direct references to each other
- Changing one component breaks others
- Can't reuse a component in a different context
- N-to-N relationships between objects

**Pattern:** **Mediator**
- Components communicate only through the mediator
- Mediator encapsulates the interaction logic
- Components become reusable

### "Need to notify multiple objects of changes"

**Symptoms:**
- One object's state change should update several others
- Don't know all observers at compile time
- Observers should be addable/removable dynamically
- Event-driven or reactive architecture

**Pattern:** **Observer**
- Publisher manages subscriber list
- Notifies all subscribers on state change
- Subscribers can subscribe/unsubscribe at runtime

### "Sequential processing with variable handlers"

**Symptoms:**
- Request goes through multiple processing steps
- Different requests need different handlers
- Processing order or handler set changes at runtime
- Middleware pipelines

**Pattern:** **Chain of Responsibility**
- Each handler processes or forwards to next
- Client doesn't know which handler processes the request
- Easy to add/remove/reorder handlers

### "Nearly identical algorithms with minor step differences"

**Symptoms:**
- Multiple classes with copy-pasted methods differing in a few lines
- Algorithm structure is the same, details vary
- Framework with extension points for customization

**Pattern:** **Template Method** (inheritance-based) or **Strategy** (composition-based)
- Template Method: define skeleton in superclass, let subclasses override specific steps
- Strategy: extract varying parts into interchangeable strategy objects
- Prefer Strategy when you want runtime flexibility; Template Method when you control the extension points

### "Need to traverse a complex structure"

**Symptoms:**
- Custom traversal of trees, graphs, or other complex structures
- Multiple traversal algorithms needed
- Want to hide collection internals from traversal code
- Need to iterate in parallel or lazily

**Pattern:** **Iterator**
- Encapsulate traversal in an iterator object
- Collection provides appropriate iterator
- Client uses uniform iteration interface

### "Need to save/restore object state"

**Symptoms:**
- Undo/redo functionality
- Checkpoints or save points
- Transaction rollback
- Need state snapshots without exposing internals

**Pattern:** **Memento**
- Object creates snapshot of its own state
- External caretaker stores snapshots
- Restore without violating encapsulation

### "Need to add operations to a class hierarchy without modifying it"

**Symptoms:**
- Operations that apply to many different element types
- Can't modify the element classes (third-party, stable API)
- Multiple distinct operations on the same structure
- AST processing, serialization, rendering

**Pattern:** **Visitor**
- New operations added as new visitor classes
- Elements accept visitors via double dispatch
- Each visitor implements the operation for each element type

---

## 5. Pattern Decision Matrix

Quick reference for choosing between similar patterns:

| If you need to... | Consider |
|---|---|
| Create objects without specifying concrete classes | Factory Method → Abstract Factory |
| Build complex objects step by step | Builder |
| Copy objects | Prototype |
| Ensure single instance | Singleton |
| Make incompatible interfaces work together | Adapter |
| Separate abstraction from implementation | Bridge |
| Treat trees uniformly | Composite |
| Add responsibilities dynamically | Decorator |
| Simplify complex subsystem access | Facade |
| Share state between many objects | Flyweight |
| Control access to an object | Proxy |
| Pass request through a handler chain | Chain of Responsibility |
| Encapsulate a request as an object | Command |
| Traverse a collection | Iterator |
| Centralize complex communication | Mediator |
| Save/restore state | Memento |
| Notify objects of state changes | Observer |
| Change behavior based on internal state | State |
| Swap algorithms at runtime | Strategy |
| Define algorithm skeleton with variable steps | Template Method |
| Add operations without modifying classes | Visitor |

---

## 6. Patterns That Are Commonly Confused

### Strategy vs. State
- **Strategy**: algorithms are independent, client selects
- **State**: states know about each other, trigger transitions
- Both have identical structure — the difference is intent and dependency between variants

### Adapter vs. Proxy vs. Decorator
- **Adapter**: changes the interface
- **Proxy**: same interface, controls access
- **Decorator**: same interface, adds behavior
- All wrap another object — the difference is why

### Factory Method vs. Abstract Factory vs. Builder
- **Factory Method**: one method, one product, subclass decides
- **Abstract Factory**: multiple methods, family of products, ensuring compatibility
- **Builder**: step-by-step construction of one complex product

### Mediator vs. Observer vs. Chain of Responsibility
- **Mediator**: centralized coordination, components know mediator
- **Observer**: distributed notification, subscribers independent
- **Chain of Responsibility**: sequential processing, each handler decides to process or pass

### Composite vs. Decorator
- **Composite**: tree of objects, uniform treatment of leaves and containers
- **Decorator**: chain of wrappers around one object, adding behaviors
- Similar recursive structure — different purpose

### Template Method vs. Strategy
- **Template Method**: inheritance-based, subclass overrides steps
- **Strategy**: composition-based, inject algorithm object
- Strategy is more flexible (runtime swap); Template Method gives more structural control
