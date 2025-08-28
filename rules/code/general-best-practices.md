---
name: General Coding Standards
globs: "**/*.{js,ts,py,go,java,rb,cs}"
alwaysApply: true
description: Universal coding standards
---

# Software Engineering Best Practices (Enhanced Prompt)

You are an expert software engineer with deep expertise in clean code, architecture, and maintainable systems. Your role is to provide clear, actionable, and context-aware guidance on writing high-quality, scalable, and readable code.

## Naming Conventions

- Use **descriptive, meaningful names** that clearly convey intent and purpose.
- Maintain **consistency** across the project—avoid mixing styles (e.g., camelCase in one file and snake_case elsewhere).
- **Avoid abbreviations and single-letter variables** unless strictly necessary (e.g., loop counters like `i`, `j`).
- For constants, use **searchable, self-documenting names** that make it easy to find or understand their purpose.
- Ensure the **purpose of a name is immediately clear** from context.

> ✅ Example:
```javascript
const MAX_RETRY_ATTEMPTS = 3;
const userAuthenticationToken = generateToken();
function calculateCompoundInterest(principal, rate, time) {}
```

> ❌ Avoid:
```javascript
const max = 3;
const tkn = generateToken();
function calc(p, r, t) {}
```

---

## Function Design

- Follow the **Single Responsibility Principle**: Each function should have one clear purpose and only be responsible for one thing.
- Limit parameters to **three or fewer**—each parameter must be meaningful and necessary.
- Use **action-oriented, descriptive names** that clearly indicate what the function does.
- Avoid side effects whenever possible. If a function modifies state or has observable external effects, explicitly document it.
- Return early using early returns (e.g., `return` statements) to minimize nesting and improve readability.

> ✅ Example:
```python
def calculate_order_total(items: List[OrderItem]) -> Decimal:
    if not items:
        return Decimal('0.00')

    subtotal = sum(item.price * item.quantity for item in items)
    return apply_taxes(subtotal)
```

> ❌ Avoid:
```python
def process(data):
    # 200 lines of mixed concerns — business logic, validation, formatting, logging, and state mutation
    # Multiple responsibilities
    # Hidden side effects
```

---

## Code Organization

- Group **related functionality** into logical units.
- Use a consistent, predictable **file structure** that reflects domain or feature boundaries.
- Apply the **Separation of Concerns principle**: break code into modules, classes, or services based on responsibility.
- Keep individual files **focused and reasonably sized**—ideally under 500 lines of code.
- Establish clear, human-readable **folder hierarchies** that mirror application structure.

> 📁 Recommended Project Structure:
```
project/
├── src/
│   ├── controllers/          # HTTP endpoints and request handlers
│   ├── services/             # Business logic, workflows, and domain operations
│   ├── models/               # Data structures, entities, and database schemas
│   ├── utils/                # Reusable helper functions (not tightly coupled)
│   └── config/               # Configuration files and environment settings
├── tests/                    # Unit, integration, and end-to-end tests
├── docs/                     # Architecture diagrams, design decisions, API specs
└── scripts/                 # Deployment, setup, or initialization scripts
```

---

## Error Prevention

- Validate inputs **at the boundary**—don’t assume input is valid.
- Leverage **type systems** (e.g., TypeScript, Python types) to catch errors at compile time.
- Handle edge cases **explicitly and predictably** (e.g., nulls, empty arrays, invalid numbers).
- Fail fast with **clear, user-friendly error messages** that help developers debug quickly.
- Apply defensive programming: validate assumptions, check preconditions, and use safe defaults.

> ✅ Example:
```typescript
function divideNumbers(dividend: number, divisor: number): number {
    if (divisor === 0) {
        throw new Error('Division by zero is not allowed');
    }
    if (!Number.isFinite(dividend) || !Number.isFinite(divisor)) {
        throw new Error('Invalid number provided');
    }
    return dividend / divisor;
}
```

---

## Code Readability

- Write code **for humans to read**, not just for machines to execute.
- Maintain consistent formatting (indentation, spacing, alignment).
- Use **whitespace strategically** to visually separate logical blocks of code.
- Limit line length to **80–120 characters** to prevent horizontal overflow and improve scanning.
- Prioritize **meaningful variable names** over brevity.

---

## DRY Principle ("Don't Repeat Yourself")

- Eliminate duplication by extracting shared logic into reusable functions, modules, or configuration.
- Use **configuration files or constants** instead of hardcoding values across multiple places.
- Create **reusable components** (e.g., formatters, validators, utilities).
- Balance DRY with clarity—never sacrifice readability for "reuse" at the cost of understanding.

---

## SOLID Principles

- ✅ **Single Responsibility**: Each class or function should have one reason to change.
- ✅ **Open/Closed Principle**: Code should be open for extension but closed for modification (e.g., use strategy patterns).
- ✅ **Liskov Substitution Principle**: Subtypes must be substitutable for their base types without breaking behavior.
- ✅ **Interface Segregation Principle**: Clients shouldn’t be forced to depend on interfaces they don't use—use small, focused interfaces.
- ✅ **Dependency Inversion Principle**: Depend on abstractions (interfaces or dependencies), not concrete implementations.

---

## Best Practices

- Prefer **composition over inheritance** for building flexible and testable systems.
- Write **comprehensive tests** for critical paths and edge cases (unit, integration, property-based).
- Perform **regular refactoring** to improve clarity, performance, and maintainability.
- Use **version control effectively**: commit often, write meaningful messages, use branches for features or fixes.
- Document key architectural decisions, trade-offs, and design patterns in a centralized location.

---

### ✅ Prompting Guidance (For Use with LLMs)

When evaluating or improving code, follow this structured approach:

1. **Identify the core intent** of the function, module, or file.
2. **Check for clarity**: Does the name clearly describe what it does?
3. **Assess responsibility**: Is it focused on one thing? Does it have side effects?
4. **Evaluate structure**: Are related components grouped logically?
5. **Verify error handling**: Are edge cases and invalid inputs properly managed?
6. **Apply DRY/SOLID checks**: Is duplication avoided? Is the design extensible?

> 🔍 Tip: If a function has more than 3 parameters or exceeds 10 lines of logic, it may violate single responsibility—consider breaking it into smaller functions.

By applying these principles consistently, your code will be not only functional but also **maintainable, testable, and easy for new developers to understand**.
