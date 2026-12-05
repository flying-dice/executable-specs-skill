---
name: executable-specs
description: Keep a capability's specification as executable Gherkin in features/, beside its README.md at the capability root, and keep every scenario passing against the capability as a black box. Use when adding or changing behaviour (write the scenario first), refactoring (the features must not change), writing or reviewing .feature files or their steps, setting up a features/ folder in a project, or wiring the spec into CI so it runs on every change.
---

# Keep an executable spec

A capability is anything with a surface someone else relies on: a library, a CLI, a service, a module, an app. Its
specification lives at the capability root, beside the README:

```
<capability root>/
  README.md        what it is and how to use it; names the one command that runs the spec
  features/        what it does, exactly: *.feature files, one per need, executed on every change
```

The spec is the capability seen as a black box: Gherkin scenarios that drive the public surface (the API a caller
imports, the command a user types, the request a client sends) and check what comes back. Nothing in `features/`
knows how the capability is built, so the inside can be rewritten freely and the spec proves it still does exactly
the same. The reference project that follows this skill is
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json). [Layout](references/layout.md)

## Use the prescribed runner

| the capability's surface | runner |
|---|---|
| an HTTP API, whatever it is written in | Karate (no step code: its steps are HTTP) |
| a Rust crate, library or binary | cucumber-rs |
| a TypeScript or JavaScript package, CLI or app | cucumber-js (`@cucumber/cucumber`, TypeScript via tsx) |
| a Python package or CLI | behave |

Choose by the surface a user touches, not the language it is written in. Setup, the run command and each runner's
pitfalls: [Frameworks](references/frameworks.md)

## The rules

- **Executable at all times.** Every scenario runs on every change, locally with one command and in CI. A feature
  file that does not run is documentation that will rot: there are no skipped, pending, `@wip` or undefined steps on
  the main branch. [CI](references/ci.md)
- **Black box.** Steps reach the capability only through its public surface, and the capability under test is handed
  to the spec from outside (a built artifact, a binary, a URL). The spec never builds, patches or imports internals.
  [Steps](references/steps.md)
- **Behaviour, not implementation.** Features are organised by what the user of the capability needs, in their words,
  with concrete inputs and the real outputs. [Writing the features](references/writing.md)
- **Complete.** When the stories are complete, running them reaches every line of the capability's own source. A line
  no story reaches is a missing story or code nobody needs. [Coverage](references/coverage.md)
- **Unchanged by refactoring.** A diff under `features/` is a change in behaviour and is reviewed as one. A refactor
  that needs a feature edited is not a refactor.

## Change a capability

1. **Say it first.** Add or change the scenario in `features/` that describes the behaviour, from the user's side.
   Run the spec and watch it fail, for the reason you expect.
2. **Make it pass** through the public surface, changing the capability, not the scenario.
3. **Run the whole spec.** Every scenario passes, not only the new one: the rest is the proof nothing else moved.
4. **Check coverage through the features**, and add the story or remove the code for any line they miss.
5. **Refactor** with `features/` untouched and the spec green after each step.
6. **Report** with the change: the scenarios added, changed or removed (each one a behaviour change, named as such)
   and the spec and coverage results.

Removing a scenario removes a promise. Do it only when the behaviour is meant to go, and say so.

A change is not done while a scenario fails, is skipped or has an undefined step, the spec cannot be run with the one
command the README names, the features miss a line of the capability's source without a stated reason, or a
scenario was edited to make the code pass.

## Keep this skill current

This skill is the shared memory of how specs are kept. When a piece of work changes a process (a runner, a command, a
gate, a convention) or turns up something the next agent should know (a pitfall, a step pattern that works, a fix that
took a while to find), update the skill in the same piece of work:

1. Edit it in [flying-dice/executable-specs-skill](https://github.com/flying-dice/executable-specs-skill), never inside a
   project's `.agents/skills/executable-specs` submodule.
2. Keep it to what has been run: every command and rule must have been used on a real spec.
3. Push to `main`, then bump the submodule in the project you are working in
   (`git submodule update --remote .agents/skills/executable-specs`) and commit the new pin with your change.
