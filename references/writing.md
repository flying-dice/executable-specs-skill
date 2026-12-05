# Writing the features

Write for the person who uses the capability. A scenario is a promise to them, so it says what they do and what they
get, in their terms, with nothing about how it is achieved.

## Stories, not functions

Organise features by what the user needs, not by the shape of the code. Each opens with one story:

```gherkin
Feature: Edit a JSON document without corrupting it
  As a module developer
  I want a document I decode and encode again to come back the same
  So that I can read a file or a response, change it, and write it back
```

A starting set that fits most capabilities:

| feature | the need |
|---|---|
| the capability's own verbs (`encode.feature`, `deploy.feature`, `search.feature`) | do the thing, get the result |
| `round-trip.feature` | what goes in comes back out unchanged, where that is the point |
| `failures.feature` | be told why something cannot be done, without a crash; a wrong call fails loudly |
| `untrusted-input.feature` | hostile or oversized input is refused safely |
| `install.feature` (or `require`, `startup`) | get it running the way a user would; refused when not allowed |
| `contract.feature` (or `types`) | the published surface (types, schema, help text) matches what is really there |
| `performance.feature` | a bound the user relies on, stated against a named baseline |

## Scenarios

- **One behaviour per scenario**, named by what it means to the user: "An empty array stays an array, and an empty
  object an object", not "test empty collections".
- **Concrete examples.** Real inputs and the capability's real output in the steps:
  `When I encode { "build", "release", 3 }` / `Then I get the JSON ["build","release",3]`. A reader should be able
  to try the same thing by hand.
- **The whole contract a user sees:** the value, the error for bad content (check its message), the failure for a wrong
  call, exit codes and output streams for a CLI, status and body for an API.
- **No machinery.** No mocks, internal class names, database tables, request IDs, hosts or test helpers in the
  Gherkin. If a scenario only makes sense to someone who has read the code, it is a unit test.
- **Equivalence where order is not promised.** Compare unordered output for equivalence ("Then I get JSON equivalent
  to …") and ordered output exactly.
- **`Background` only for what every scenario shares**, and `Scenario Outline` only where the rows are the same
  behaviour over different data, each row worth reading.
- **Given for state, When for the one action, Then for what is observed.** One When per scenario; several Thens are
  fine if they observe the same result.

## Gherkin pitfalls

- Table cells only escape `\|`, `\\` and `\n`. Put other backslashes in step text, and name inputs a cell cannot
  spell (`a table that contains itself`, `text that is not UTF-8`, `empty text`), mapping them in the steps.
- Avoid step wordings where one is a prefix of another ("I decode …" and "I decode and encode …"): regex-matched
  runners report an ambiguous match. Prefer distinct shapes ("When the JSON … is decoded and encoded again").
- Keep tags few and meaningful (`@slow`, `@needs-network`) and use them only to schedule where a scenario runs, never
  to stop it running. See ci.md.
