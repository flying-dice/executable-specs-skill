# Layout

## The capability root

The capability root is the folder that owns one capability: the folder a user of it would open first. It holds the
README and the spec side by side:

```
README.md               what the capability is, how to use it, the command that runs the spec
features/*.feature      the executable spec, one file per need                    references/writing.md
<step code>             where the runner expects it (below)                       references/steps.md
<source>                the capability itself: src/, lib/, cmd/, …
.github/workflows/      runs the spec on every change                             references/ci.md
.agents/skills/executable-specs   this skill (submodule); .claude/skills/executable-specs links to it
```

In a repository with several capabilities (a monorepo, a workspace of packages, a set of services), each one has its
own root with its own `README.md` and `features/`. Do not gather every capability's features into one top-level
folder: the spec moves, is versioned and is released with the capability it describes.

## The README

The README says what the capability is for and points at the spec as the exact account of what it does:

- one line linking `features/` as the specification;
- the single command that runs it (`kit spec`, `make spec`, `npm run spec`, `cargo test --test spec`, …), and what it
  needs from outside, such as the built artifact or a URL;
- nothing that contradicts a scenario. Where the README and a feature disagree, the feature is right, because it runs.

Usage examples in the README are good; behaviour that matters belongs in a scenario as well, so it is checked.

## Step code

Keep `features/` for the `.feature` files and put the step code where the runner looks for it:

| runner | features | steps |
|---|---|---|
| Karate | `features/` | none; `features/karate-config.js` reads the URL under test |
| cucumber-rs | `features/` | a `[[test]] harness = false` target, `tests/spec.rs` |
| cucumber-js | `features/` | `features/step_definitions/` (named in `cucumber.mjs`) |
| behave | `features/` | `features/steps/`, `features/environment.py` (required there) |

Which runner a capability uses is prescribed in frameworks.md.

Name the files by need, not by function, endpoint or class (`round-trip.feature`, not `encoder.feature`).
