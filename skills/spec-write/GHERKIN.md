# Gherkin guide

The reader is a person deciding whether the behavior is right. The runner is second.

## Shape

```gherkin
Feature: Free delivery
  VIP customers are offered free delivery on books, to encourage repeat orders.

  Rule: VIP customers get free delivery on 5 or more books

    Scenario Outline: The offer depends on the number of books
      Given a VIP customer with <books> books in the cart
      When they check out
      Then free delivery is <offer>

      Examples:
        | books | offer       |
        | 4     | not offered |
        | 5     | offered     |

    Scenario: Regular customers pay for delivery
      Given a regular customer with 5 books in the cart
      When they check out
      Then free delivery is not offered

  Rule: The offer applies only when the cart holds nothing but books

    Scenario: A fridge in the cart removes the offer
      Given a VIP customer with 5 books and a fridge in the cart
      When they check out
      Then free delivery is not offered
```

- One `.feature` file per capability, one `Rule` per business rule, stated so it can be true or false.
- `Scenario Outline` when only the data varies. Separate scenarios when the reason varies.
- `Background` only for context every scenario in the file needs, in a few lines at most.

## Say what, not how

| Instead of | Write |
|---|---|
| `When I click "#checkout-btn"` | `When they check out` |
| `Then the API returns 403` | `Then they are told they lack permission` |
| `Then the orders table has 1 row` | `Then the order appears in their history` |

An HTTP status or field name belongs in a scenario only when the API itself is the product and its callers are the readers.

## Checklist

Each scenario:

- [ ] Illustrates its `Rule`, and would fail if that rule were broken
- [ ] Has one `When`: one behavior
- [ ] Has a `Then` that someone outside the system could observe
- [ ] Uses exact values: "5 books", "3 days", rather than "many" or "soon"
- [ ] Mentions only details that affect the outcome
- [ ] Stands alone, in any order
- [ ] Has a title that says what makes it different, unique in the file: some runners silently drop duplicates

The file:

- [ ] Uses one term per concept, taken from the project's vocabulary
- [ ] Reuses the same step wording for the same meaning
- [ ] Holds key examples only: removing any one would lose a rule or a boundary

Combinations that add no new rule belong in unit tests.
