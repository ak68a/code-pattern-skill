---
name: code-pattern
description: >
  Design pattern recognition and recommendation. Analyzes codebases for opportunities
  to apply 23 GoF design patterns across 3 categories (creational, structural, behavioral).
  Identifies code that would benefit from patterns and provides implementation guidance.
  Triggers on: design pattern requests, architecture review, code structure analysis,
  or when user says "pattern", "cp scan", or "cp".
---

# Code Pattern

Recognize design pattern opportunities and recommend implementations. Based on the GoF design pattern catalog from [refactoring.guru](https://refactoring.guru/design-patterns/catalog). This skill operates in two modes:

1. **Background Mode**: Pattern-awareness during code review and implementation
2. **Command Mode**: Explicit scanning and analysis via `cp` commands

## BACKGROUND MODE (Active During Code Reviews & Architecture Work)

When reviewing or modifying code, watch for structural indicators that suggest a design pattern would improve the code. Don't wait to be asked — flag opportunities when you see them.

### Pattern Categories at a Glance

| Category | What to Watch For |
|----------|-------------------|
| **Creational** | Complex object construction, tight coupling to concrete classes, constructor bloat |
| **Structural** | Interface mismatches, monolithic classes, excessive inheritance, tight coupling between subsystems |
| **Behavioral** | Complex conditionals, rigid algorithms, tangled communication between objects |

### When to Suggest

- During code review: note pattern opportunities alongside other feedback
- During implementation: if the code would clearly benefit from a pattern, suggest it before complexity grows
- During refactoring: identify which pattern addresses the root structural problem
- During architecture discussions: recommend patterns that fit the design constraints

### Opportunity Triage

Not every pattern opportunity needs immediate action. Use this priority:

| Priority | Action | Examples |
|----------|--------|----------|
| **High** | Suggest now — complexity is actively growing or maintainability is degrading | God class needs Facade/Mediator, switch explosion needs Strategy/State, copy-paste creation logic needs Factory |
| **Medium** | Suggest soon — code works but structure will become a problem | Hardcoded dependencies need injection, rigid algorithms need Strategy/Template Method |
| **Low** | Note for later — pattern would be nice but current code is manageable | Simple object creation could use Builder, basic iteration could use Iterator |

---

## COMMAND MODE (On-Demand)

### `cp scan` - Full Pattern Opportunity Scan

Scan the current codebase (or specified files) for design pattern opportunities across all 23 patterns. For each opportunity found:

1. **Identify** the recommended pattern by name and category
2. **Locate** the specific code (file, line, class/method)
3. **Explain** what structural problem the pattern would solve
4. **Show** what the code would look like with the pattern applied
5. **Prioritize** by impact (High / Medium / Low)

Output format:
```
## Pattern Opportunity Scan Results

### HIGH PRIORITY

#### [Pattern Name] — [Category]
- **Location**: `file.py:42` in `ClassName`
- **Indicator**: [What in the code suggests this pattern]
- **Benefit**: [What improves with this pattern]
- **Approach**: [Brief implementation guidance]

### MEDIUM PRIORITY
...

### LOW PRIORITY
...

## Summary
- Total opportunities found: [N]
- High: [N] | Medium: [N] | Low: [N]
- Top recommendation: [most impactful pattern to apply]
```

---

### `cp scan creational` - Category-Specific Scan

Scan for opportunities in a specific pattern category only. Valid categories:

| Command | Scans For |
|---------|-----------|
| `cp scan creational` | Factory Method, Abstract Factory, Builder, Prototype, Singleton |
| `cp scan structural` | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| `cp scan behavioral` | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

---

### `cp check <file-or-directory>` - Targeted Check

Scan a specific file or directory for pattern opportunities. Useful for:
- Reviewing a module's architecture before extending it
- Checking if new code would benefit from a pattern
- Validating that a refactoring used the right pattern

---

### `cp explain <pattern-name>` - Pattern Deep Dive

Get a detailed explanation of a specific design pattern:
- What it is and what problem it solves
- When to use it (and when NOT to)
- Structure and key participants
- Code indicators that suggest this pattern is needed
- Pros and cons
- Relations to other patterns

Example: `cp explain strategy`

Valid pattern names: `factory-method`, `abstract-factory`, `builder`, `prototype`, `singleton`, `adapter`, `bridge`, `composite`, `decorator`, `facade`, `flyweight`, `proxy`, `chain-of-responsibility`, `command`, `iterator`, `mediator`, `memento`, `observer`, `state`, `strategy`, `template-method`, `visitor`

---

### `cp suggest <description>` - Pattern Recommendation

Describe a design problem and get pattern recommendations:

1. Analyze the described problem
2. Recommend 1-3 applicable patterns ranked by fit
3. For each, explain why it fits and provide implementation guidance
4. Note trade-offs between the recommended patterns

Example: `cp suggest "I have multiple payment processors and need to switch between them at runtime"`

---

### `cp compare <pattern1> <pattern2>` - Pattern Comparison

Compare two patterns side by side:
- When to use each
- Key structural differences
- Common confusion points
- Decision criteria for choosing between them

Example: `cp compare strategy state`

---

### `cp summary` - Architecture Pattern Report

Generate a high-level report of pattern opportunities:

```
## Architecture Pattern Report

**Overall**: [Well-Structured / Some Opportunities / Significant Opportunities / Major Restructuring Needed]

### By Category
| Category | Opportunities Found | Priority |
|----------|-------------------|----------|
| Creational | [N] | [High/Medium/Low] |
| Structural | [N] | [High/Medium/Low] |
| Behavioral | [N] | [High/Medium/Low] |

### Top 3 Recommendations
1. [Most impactful pattern opportunity]
2. [Second most impactful]
3. [Third most impactful]

### Patterns Already in Use
- [List patterns the codebase already uses well]
```

---

## DETECTION HEURISTICS

Quick indicators for recognizing pattern opportunities during regular work:

### Creational Patterns
- **Factory Method**: `new ConcreteClass()` scattered across code? Subclasses need to control which objects are created?
- **Abstract Factory**: Creating families of related objects (UI themes, DB drivers)? Need to ensure consistency across a product family?
- **Builder**: Constructor with 5+ parameters? Building complex objects step-by-step? Need different representations of the same object?
- **Prototype**: Cloning objects to avoid expensive initialization? Need copies without depending on concrete classes?
- **Singleton**: Need exactly one instance (config, logger, connection pool)? Global access needed but global variables are unsafe?

### Structural Patterns
- **Adapter**: Integrating a library/API with an incompatible interface? Wrapping legacy code for a new system?
- **Bridge**: Class hierarchy growing in two independent dimensions? Need to switch implementations at runtime?
- **Composite**: Tree structures (file systems, UI components, org charts)? Need to treat individual and group objects uniformly?
- **Decorator**: Need to add behaviors at runtime without subclass explosion? Wrapping objects to extend functionality?
- **Facade**: Complex subsystem with many classes that clients only need a fraction of? Need a simplified interface?
- **Flyweight**: Thousands of similar objects consuming too much memory? Many objects share identical state?
- **Proxy**: Need lazy loading, access control, logging, or caching around an object? Remote service access?

### Behavioral Patterns
- **Chain of Responsibility**: Sequential processing (middleware, validators, handlers)? Don't know which handler should process a request?
- **Command**: Need undo/redo? Queueing operations? Same action triggered from multiple places (button, menu, shortcut)?
- **Iterator**: Complex data structure needs multiple traversal methods? Want to hide collection internals?
- **Mediator**: Many classes tightly coupled with cross-references? Components can't be reused due to dependencies?
- **Memento**: Need to save/restore object state (undo, checkpoints)? Direct field access violates encapsulation?
- **Observer**: State changes in one object need to notify others? Subscription-based updates (events, notifications)?
- **State**: Object behavior changes based on internal state? Large conditionals switching on state values?
- **Strategy**: Multiple algorithms for the same task? Runtime algorithm switching needed? Large class with behavioral variants?
- **Template Method**: Several classes with nearly identical algorithms differing in a few steps? Need to control extension points?
- **Visitor**: Need to add operations to a class hierarchy without modifying it? Different operations on elements of a complex structure?

---

## COMMANDS SUMMARY

| Command | Action |
|---------|--------|
| `cp scan` | Full pattern opportunity scan across all categories |
| `cp scan <category>` | Scan for a specific pattern category |
| `cp check <path>` | Targeted scan of a file or directory |
| `cp explain <pattern>` | Deep dive on a specific pattern |
| `cp suggest <problem>` | Get pattern recommendations for a design problem |
| `cp compare <p1> <p2>` | Compare two patterns side by side |
| `cp summary` | Architecture pattern report |

## References

### Individual Pattern References (22 files with full detail)

#### Creational Patterns
- `references/patterns/creational/factory-method.md` - Factory Method (Virtual Constructor)
- `references/patterns/creational/abstract-factory.md` - Abstract Factory
- `references/patterns/creational/builder.md` - Builder
- `references/patterns/creational/prototype.md` - Prototype (Clone)
- `references/patterns/creational/singleton.md` - Singleton

#### Structural Patterns
- `references/patterns/structural/adapter.md` - Adapter (Wrapper)
- `references/patterns/structural/bridge.md` - Bridge
- `references/patterns/structural/composite.md` - Composite (Object Tree)
- `references/patterns/structural/decorator.md` - Decorator (Wrapper)
- `references/patterns/structural/facade.md` - Facade
- `references/patterns/structural/flyweight.md` - Flyweight (Cache)
- `references/patterns/structural/proxy.md` - Proxy

#### Behavioral Patterns
- `references/patterns/behavioral/chain-of-responsibility.md` - Chain of Responsibility
- `references/patterns/behavioral/command.md` - Command (Action, Transaction)
- `references/patterns/behavioral/iterator.md` - Iterator
- `references/patterns/behavioral/mediator.md` - Mediator (Intermediary, Controller)
- `references/patterns/behavioral/memento.md` - Memento (Snapshot)
- `references/patterns/behavioral/observer.md` - Observer (Event-Subscriber, Listener)
- `references/patterns/behavioral/state.md` - State
- `references/patterns/behavioral/strategy.md` - Strategy
- `references/patterns/behavioral/template-method.md` - Template Method
- `references/patterns/behavioral/visitor.md` - Visitor

### Detection Guide
- `references/pattern-detection-guide.md` - Code-level indicators, decision trees, and commonly-confused-patterns guide

### Code Examples (220 files across 10 languages)
- `references/examples/{language}/{category}/{pattern}.md`
- Each file contains: language-specific usage tips, identification hints, fully commented conceptual code examples, and execution output
- **Languages:** C# (`csharp`), C++ (`cpp`), Go (`go`), Java (`java`), PHP (`php`), Python (`python`), Ruby (`ruby`), Rust (`rust`), Swift (`swift`), TypeScript (`typescript`)
- **Categories:** `creational`, `structural`, `behavioral`
- Example path: `references/examples/python/behavioral/strategy.md`
