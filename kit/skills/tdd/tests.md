# Tests worth keeping

A useful test exercises actual behavior and detects a plausible wrong implementation. It should remain useful when internal code is reorganized without changing the contract.

## Independent expected outcomes

For an invoice with a documented 10% discount, a worked example gives an expected total of 135 for a subtotal of 150:

```typescript
expect(invoiceTotal({ subtotal: 150, discountPercent: 10 })).toBe(135);
```

Calculating the expectation with the production helper under test supplies no independent check:

```typescript
const expected = invoiceTotal(input);
expect(invoiceTotal(input)).toBe(expected);
```

Copying the production algorithm into the test can reproduce its mistakes. Use the specification, a separately worked result, an independent implementation, or a meaningful invariant that constrains the answer. A property test can be useful; choose properties that incorrect behavior would violate.

## Test the contract

For user creation, checking that the created user can be retrieved exercises a meaningful contract. Checking only that an internal persistence helper was called can pass while retrieval is broken.

Interaction counts or ordering can be valid contracts: charging a customer once is significant behavior. Distinguish that from assertions that merely freeze an incidental internal call sequence.

Use several assertions when they establish one scenario, such as a returned value and a required state change. Use separate cases for independently meaningful outcomes. Avoid multiplying tests for identical behavior solely to achieve one assertion per test.

## Proportionate coverage

Inspect existing coverage before adding a new case. Add realistic failures, boundary conditions, and previous regressions that matter to the change. Parameterize genuinely similar cases when it improves clarity.

Prefer a focused extension to new test scaffolding. Large fixtures, generic factories, snapshot churn, and overlapping browser/unit checks should earn their maintenance cost by catching distinct failures.

When reviewing a test, ask which plausible defect would make it fail and which irrelevant refactor would also make it fail. Improve or omit a test that cannot distinguish meaningful correctness from incidental structure.
