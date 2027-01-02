# Gherkin guide

The reader is a person deciding whether the behavior is right. The runner is second.

## Shape

```gherkin
Feature: Appointment cancellation
  Patients can cancel appointments themselves, so the clinic can fill the slot with someone else.

  Rule: Cancelling costs $20 with less than 24 hours' notice, and is free otherwise

    Scenario Outline: The fee depends on the notice given
      Given a patient whose appointment starts in <notice> hours
      When they cancel the appointment
      Then they are charged <fee>

      Examples:
        | notice | fee |
        | 23     | $20 |
        | 24     | $0  |

  Rule: Cancelling is free at any time once the clinic has rescheduled the appointment

    Scenario: A late cancellation is free after the clinic reschedules
      Given a patient whose appointment starts in 2 hours
      And the clinic has rescheduled the appointment
      When they cancel the appointment
      Then they are charged $0
```

- One `.feature` file per capability, one `Rule` per business rule, stated so it can be true or false.
- `Scenario Outline` when only the data varies. Separate scenarios when the reason varies.
- `Background` only for context every scenario in the file needs, in a few lines at most.

## Say what, not how

| Instead of | Write |
|---|---|
| `When I click "#cancel-btn"` | `When they cancel the appointment` |
| `Then the API returns 403` | `Then they are told they lack permission` |
| `Then the appointments table has 0 rows` | `Then the appointment is gone from their schedule` |

An HTTP status or field name belongs in a scenario only when the API itself is the product and its callers are the readers.

## Checklist

Each scenario:

- [ ] Illustrates its `Rule`, and would fail if that rule were broken
- [ ] Has one `When`: one behavior
- [ ] Has a `Then` that someone outside the system could observe
- [ ] Uses exact values: "24 hours", "$20", rather than "many" or "soon"
- [ ] Mentions only details that affect the outcome
- [ ] Stands alone, in any order
- [ ] Has a title that says what makes it different, unique in the file: some runners silently drop duplicates

The file:

- [ ] Uses one term per concept, taken from the project's vocabulary
- [ ] Reuses the same step wording for the same meaning
- [ ] Holds key examples only: removing any one would lose a rule, a boundary, or an input of a calculation

Combinations that add none of these belong in unit tests.
