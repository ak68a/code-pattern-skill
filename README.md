# Code Pattern Skill

Design pattern recognition and recommendation for any codebase. Identifies opportunities to apply 23 GoF design patterns across 3 categories and provides implementation guidance.

Based on the design pattern catalog from [refactoring.guru](https://refactoring.guru/design-patterns/catalog).

## Who this is for

- Developers who want to recognize design pattern opportunities in existing code
- Teams using AI coding assistants for architecture review
- Anyone learning to apply GoF design patterns in practice

## How to Use This Skill

### Option A: Using skills.sh (recommended)

Install this skill with a single command:

```bash
npx skills add https://github.com/ak68a/code-pattern-skill --skill code-pattern-skill
```

Then use the skill in your AI agent:
> Scan this project for design pattern opportunities

### Option B: Claude Code Plugin

#### Personal Usage

1. Add the marketplace:

```bash
/plugin marketplace add ak68a/code-pattern-skill
```

2. Install the Skill:

```bash
/plugin install code-pattern@code-pattern-skill
```

#### Project Configuration

To automatically provide this Skill to everyone working in a repository, configure the repository's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "code-pattern@code-pattern-skill": true
  },
  "extraKnownMarketplaces": {
    "code-pattern-skill": {
      "source": {
        "source": "github",
        "repo": "ak68a/code-pattern-skill"
      }
    }
  }
}
```

### Option C: Manual install

1. Clone this repository
2. Install or symlink the `code-pattern-skill/` folder following your tool's official skills installation docs
3. Use your AI tool and ask it to use the "code-pattern" skill

## What This Skill Detects

### Creational Patterns

Object creation mechanisms that increase flexibility and reuse.

| Pattern | What It Is |
|---------|------------|
| **Factory Method** | Subclass decides which object to create |
| **Abstract Factory** | Produce families of related objects without concrete classes |
| **Builder** | Construct complex objects step by step |
| **Prototype** | Copy existing objects without depending on their classes |
| **Singleton** | Ensure a class has only one instance |

### Structural Patterns

How to assemble objects and classes into larger, flexible structures.

| Pattern | What It Is |
|---------|------------|
| **Adapter** | Make incompatible interfaces work together |
| **Bridge** | Split abstraction from implementation to vary independently |
| **Composite** | Compose objects into trees, treat uniformly |
| **Decorator** | Add behaviors dynamically by wrapping objects |
| **Facade** | Simplified interface to a complex subsystem |
| **Flyweight** | Share state to support many similar objects efficiently |
| **Proxy** | Placeholder that controls access to another object |

### Behavioral Patterns

Algorithms and assignment of responsibilities between objects.

| Pattern | What It Is |
|---------|------------|
| **Chain of Responsibility** | Pass requests along a chain of handlers |
| **Command** | Encapsulate requests as objects for queuing, undo, logging |
| **Iterator** | Traverse a collection without exposing its internals |
| **Mediator** | Centralize complex communication between objects |
| **Memento** | Save and restore object state without breaking encapsulation |
| **Observer** | Notify multiple objects about state changes via subscription |
| **State** | Object changes behavior when internal state changes |
| **Strategy** | Define interchangeable algorithms in separate classes |
| **Template Method** | Define algorithm skeleton, let subclasses override steps |
| **Visitor** | Add operations to a class hierarchy without modifying it |

## Commands

| Command | When to Use |
|---------|-------------|
| `cp scan` | Full pattern opportunity scan across all categories |
| `cp scan <category>` | Scan a specific category (creational, structural, behavioral) |
| `cp check <path>` | Check a specific file or directory |
| `cp explain <pattern>` | Learn about a specific pattern |
| `cp suggest <problem>` | Get pattern recommendations for a design problem |
| `cp compare <p1> <p2>` | Compare two patterns side by side |
| `cp summary` | Get an architecture pattern report |

## Skill Structure

```text
code-pattern-skill/
  SKILL.md
  references/
    pattern-detection-guide.md    - Code indicators and decision trees
    patterns/                     - 22 detailed pattern reference files
      creational/                 - Factory Method, Abstract Factory, Builder, Prototype, Singleton
      structural/                 - Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
      behavioral/                 - Chain of Responsibility, Command, Iterator, Mediator, Memento,
                                    Observer, State, Strategy, Template Method, Visitor
    examples/                     - 220 code example files (22 patterns × 10 languages)
      python/                     - Python implementations
        creational/               - factory-method.md, abstract-factory.md, builder.md, ...
        structural/               - adapter.md, bridge.md, composite.md, ...
        behavioral/               - strategy.md, observer.md, command.md, ...
      typescript/                 - TypeScript implementations
        creational/ structural/ behavioral/
      go/                         - Go implementations
        creational/ structural/ behavioral/
      java/ csharp/ cpp/ php/ ruby/ rust/ swift/
        creational/ structural/ behavioral/
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This skill is open-source and available under the MIT License. See [LICENSE](LICENSE) for details.
