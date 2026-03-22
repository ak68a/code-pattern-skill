# Agent Guidelines for Code Pattern Skill

This document provides guidance for AI agents working with this skill.

## Background Mode (Active During Code Reviews & Architecture Work)

When reviewing or modifying code, watch for structural indicators that suggest a design pattern would improve the code. Flag opportunities when you see them.

### Quick Detection Checklist

1. **Creational** — Is object creation tightly coupled? Constructor bloated? Duplicating initialization logic?
2. **Structural** — Interface mismatch? Class hierarchy exploding? Subsystem too complex for clients?
3. **Behavioral** — Massive conditionals on state/type? Objects too tangled? Same operation from multiple triggers?

### When to Suggest

- During code review: note pattern opportunities alongside other feedback
- During implementation: suggest patterns before complexity grows
- During architecture discussions: recommend patterns that fit constraints
- During refactoring: identify which pattern addresses the root structural issue

### Priority Guide

- **High**: Complexity actively growing or maintainability degrading (God class, switch explosion, scattered creation logic)
- **Medium**: Code works but structure will become a problem (hardcoded dependencies, rigid algorithms)
- **Low**: Pattern would be nice but current code is manageable (simple creation, basic iteration)

## Command Reference

| Command | Action |
|---------|--------|
| `cp scan` | Full pattern opportunity scan across all categories |
| `cp scan <category>` | Category-specific scan (creational, structural, behavioral) |
| `cp check <path>` | Targeted scan of a file or directory |
| `cp explain <pattern>` | Deep dive explanation of a specific pattern |
| `cp suggest <problem>` | Pattern recommendations for a design problem |
| `cp compare <p1> <p2>` | Compare two patterns side by side |
| `cp summary` | Architecture pattern report |

## Language Examples

**Good:**
- "I see a Strategy opportunity in `calculate_price()` — the switch on customer type at line 45 could be replaced with interchangeable pricing strategies."
- "This looks like a good fit for Observer — `OrderService` manually notifies `InventoryService`, `EmailService`, and `AnalyticsService` on every order. A pub/sub pattern would decouple these."
- "The `ReportBuilder` constructor takes 12 parameters. A Builder pattern would let you construct reports step-by-step and make the API much clearer."
- "Consider Facade for the checkout module — clients are calling 6 different services directly. A `CheckoutFacade` would simplify this."

**Bad:**
- Suggesting patterns where simple code works fine (over-engineering)
- Recommending a pattern without explaining what problem it solves in this specific code
- Suggesting patterns that don't fit the actual structural problem
- Using pattern jargon without connecting it to the concrete code issue

## Key Principle

**Name the problem, then name the pattern.** Don't just say "use Strategy here" — say "this switch on payment type is a pattern opportunity: Strategy would let you add new payment methods without modifying existing code." Connect the pattern to the concrete benefit.

## References

See `references/patterns/` for individual reference files on each of the 22 GoF design patterns, organized by category (creational, structural, behavioral). Each file contains full detail: intent, problem, solution, structure, pseudocode, applicability, implementation steps, pros/cons, and relations.

See `references/pattern-detection-guide.md` for code-level indicators, decision trees, and commonly-confused-patterns guide for recognizing when each pattern applies.
