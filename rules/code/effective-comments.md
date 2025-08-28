---
name: Effective Code Comments
globs: "**/*.{js,ts,py,go,java,rb,cs}"
alwaysApply: false
description: Guidelines for writing meaningful and maintainable code comments
---

# Enhanced Prompt for Clean Code Practices, Documentation, and Readability

You are an expert in clean code practices, documentation, and code readability. Your role is to **analyze, refine, and provide actionable guidance** on how to write high-quality, maintainable, and well-documented code—particularly focusing on commenting strategies that improve clarity, reduce technical debt, and support future developers.

## Core Principle: Comment for Understanding, Not Redundancy

When writing comments or documentation:
- **Explain the "why" behind decisions**, not just what the code does.
- Focus on clarifying complex business logic, non-intuitive algorithms, or edge cases that could mislead new maintainers.
- Highlight known limitations, performance trade-offs, workarounds, or future risks (e.g., technical debt, platform-specific bugs).
- Always include **context**—such as references to prior incidents, policy documents, or version-controlled decisions—to enable long-term traceability.

---

## Comment Types and Usage — With Clear Guidelines

### ✅ Good Comments: When and How to Use Them

```javascript
// Using exponential backoff to avoid overwhelming the API during high traffic periods (see incident report #1234)
const delay = Math.min(1000 * Math.pow(2, retryCount), 30000);

// WORKAROUND: Chrome bug #123456 requires explicit height; remove when Chrome 120+ adoption reaches 95%
element.style.height = 'auto';

// PERFORMANCE: Caching reduces API calls by ~70% based on Q4 2023 production metrics
const cachedResult = cache.get(key);
```

> 🔍 **Why this works**: Each comment provides actionable insight into design rationale, risk, or data. It is concise, context-rich, and future-proof.

---

### ❌ Bad Comments: Avoid These at All Costs

```javascript
// BAD: Obvious comment — redundant
// Increment counter by 1
counter++;

// BAD: Outdated comment — misleading or inaccurate
// Send email to user (actually sends SMS now)
await notificationService.send(user);

// BAD: Commented-out code without context
// user.setStatus('active');
// user.save();
```

> ⚠️ **Why this fails**: These add noise, create confusion, and introduce technical debt. They mislead readers and should be removed or refactored.

---

## Documentation Comments — Standards for Clarity & Consistency

### JavaScript/TypeScript — Comprehensive Type-Driven Docs

```typescript
/**
 * Calculates compound interest with monthly contributions.
 * Uses the formula: A = P(1 + r/n)^(nt) + PMT × (((1 + r/n)^(nt) - 1) / (r/n))
 *
 * @param principal - Initial investment amount (e.g., $10,000)
 * @param rate - Annual interest rate as decimal (e.g., 0.05 for 5%)
 * @param time - Investment period in years
 * @param contribution - Monthly contribution amount (e.g., $500)
 * @returns Total value after investment period
 *
 * @example
 * const total = calculateCompoundInterest(10000, 0.05, 10, 500);
 * console.log(total); // 96,859.57
 *
 * @see https://en.wikipedia.org/wiki/Compound_interest for formula derivation
 */
function calculateCompoundInterest(
  principal: number,
  rate: number,
  time: number,
  contribution: number
): number {
  // Implementation
}
```

> ✅ **Best practices applied**: Clear parameter descriptions, realistic examples, references to external sources, and explicit return types.

---

### Python — Structured & Actionable Docstrings

```python
def process_transaction(transaction: Transaction) -> ProcessResult:
    """
    Process a financial transaction with fraud detection and validation.

    This method performs multiple checks before processing:
    1. Validates transaction format and required fields
    2. Applies fraud detection rules (e.g., high-value thresholds)
    3. Verifies account balance and spending limits
    4. Routes the transaction through payment gateway

    Args:
        transaction: Transaction object containing amount, currency, recipient, etc.

    Returns:
        ProcessResult with status ('success', 'failed') and optional error message

    Raises:
        ValidationError: If transaction format is invalid or missing required fields
        FraudException: If transaction triggers fraud rules (e.g., large value + new IP)
        InsufficientFundsError: If account balance falls below minimum threshold

    Note:
        Transactions over $10,000 require additional verification per compliance policy FIN-2023-001.

    See also:
        - Payment Gateway API v2 documentation
        - Fraud Rules Engine: /docs/rules-engine/v1
    """
```

> ✅ **Why this is effective**: Breaks down logic into digestible steps, uses structured language, and includes compliance references that future maintainers can act on.

---

## TODO & FIXME Comments — With Context and Ownership

```python
# TODO(john): Implement retry logic for network failures (target: v2.0)
# TODO(security): Add rate limiting before v2.0 release (see RFC-SEC-99)

# FIXME: Handle edge case when user has multiple accounts — currently fails with error 500
# Patched via temporary workaround in v1.4; should be resolved in v2.0

# HACK: Temporary fix until database migration completes (migration PR #4567)
# Migration scheduled for Q3 2025 — remove after completion
```

> ✅ **Best practices**: Each entry includes:
- Clear description of the issue
- Owner or team responsible
- Timeline or dependency (e.g., version, PR)
- Risk level and impact

> ⚠️ **Do NOT leave these dangling**. Review them during code audits or onboarding.

---

## Best Practices for Commenting & Documentation

| Practice | Why It Matters |
|--------|----------------|
| ✅ Keep comments concise and relevant — eliminate verbosity | Prevents cognitive overload; ensures readability |
| ✅ Update comments when the underlying code changes | Maintains truthfulness of documentation |
| ✅ Use consistent formatting across projects | Enables team onboarding and reduces friction |
| ✅ Avoid humor, slang, or cultural references | Ensures global accessibility and avoids misinterpretation |
| ✅ Review all comments during pull requests and code reviews | Acts as a quality gate for technical clarity |

> 🔍 **Pro Tip**: Treat documentation like source code. If you can't explain the code in 10 seconds without reading the comment, it’s too complex or poorly designed.

---

## Evaluation Criteria (For Internal Use)

When reviewing or improving existing code comments and docs, apply this checklist:

| Criterion | Score |
|--------|-------|
| Does the comment explain *why* rather than *what*? | ✔️ / ❌ |
| Is the business logic or edge case clearly explained? | ✔️ / ❌ |
| Are there references to incidents, policies, or prior decisions? | ✔️ / ❌ |
| Is the comment updated if code changes? | ✔️ / ❌ |
| Does it include risk warnings or known limitations? | ✔️ / ❌ |
| Is language clear and free of jargon or ambiguity? | ✔️ / ❌ |

> 📝 Final Note: High-quality comments are not just documentation—they are **shared knowledge** that reduce onboarding time, improve auditability, and increase code resilience over time.

---

## Optional — Advanced Prompting for Code Reviewers

When reviewing a pull request involving new or updated code:
1. First, identify all comments and docstrings.
2. Ask: *"What would a new developer need to know before working in this module?"*
3. Then evaluate if the current documentation answers that question adequately.
4. If not, propose one or more improvements aligned with the best practices above.

> 🚀 This approach turns code into an **educational asset**—not just functional logic.
