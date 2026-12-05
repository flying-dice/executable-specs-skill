# Keeping the spec green

## One command

The README names one command that builds the capability, hands it to the spec and runs every scenario. Developers,
agents and CI all use it, so "it passes on my machine" means the same thing everywhere. If the spec needs a toolchain
image or services, the command brings them (a kit image, `docker compose`), not a page of setup.

## Strict runs

An undefined, pending or skipped step fails the run. Turn it on in the runner and prove it once by adding an
undefined step and watching the command fail:

- Karate: an undefined step fails as it is; never tag a scenario `@ignore` (it is dropped and the run passes).
- cucumber-rs: `Spec::cucumber().fail_on_skipped()`; without it an undefined step is skipped and the run passes.
- cucumber-js: strict is on by default; never pass `--no-strict`.
- behave: an undefined step fails as it is; the one command passes no `--tags` filter that drops scenarios.

## In CI

- Run the whole spec on every push and pull request, and block merging on it.
- Run it against the artifact that ships (the release build, the image, the archive), on each platform it ships for.
- Publish the result (the runner's report, coverage through the features) to the job summary.
- A tag may move a scenario to another job (`@slow` nightly, `@needs-network` in a job that has it) but every tag runs
  somewhere on every change to the main branch, or on a schedule that alerts. Nothing is tagged out of running.
- No `@wip`, `@skip` or `@ignore` on the main branch. Work in progress stays on its branch until it passes.

## When it fails

A failing scenario on the main branch is the most urgent fix: either the capability broke a promise (fix the
capability) or the promise changed (change the scenario, deliberately, in its own reviewed change). Never edit a
scenario's expectation just to match what the code now does without saying the behaviour changed.
