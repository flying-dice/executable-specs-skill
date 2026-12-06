# executable-specs

> **Superseded by [fd-build](https://github.com/flying-dice/fd-build-skill).** This skill is no longer updated. Its
> content now lives in fd-build as `references/specs.md` and `references/spec-frameworks.md`, where writing the
> `.feature` files from the plan's user stories and acceptance criteria is the first step of building. Install
> fd-build at `.agents/skills/fd-build` instead, and remove this submodule as described under
> [Remove it](#remove-it).

An agent skill for spec-driven development with an executable spec: Gherkin `.feature` files in `features/`, beside
the `README.md` at the capability root, that run against the capability as a black box and pass at all times, so
every change is checked against exactly what the capability promised. It tells an agent how to

- use the prescribed runner for the capability's surface: Karate for HTTP APIs, cucumber-rs for Rust, cucumber-js
  for TypeScript and behave for Python;
- lay out a capability root: `README.md` saying what it is and the one command that runs the spec, `features/` saying
  exactly what it does;
- write the features as user stories, one behaviour per scenario, with concrete inputs and real outputs and nothing
  about the implementation;
- write steps that reach the capability only through its public surface, are handed the artifact under test from
  outside, and judge results with an independent oracle;
- change behaviour spec-first (scenario, red, green) and refactor with `features/` untouched;
- treat coverage through the features as the check that the stories are complete;
- keep the spec strict and green in CI on every change, with nothing skipped, pending or tagged out;
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill; [`references/`](references) holds the detail it links to: `layout.md`,
`frameworks.md`, `writing.md`, `steps.md`, `coverage.md` and `ci.md`. The reference project that follows it is
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json).

## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/executable-specs-skill.git .agents/skills/executable-specs
mkdir -p .claude/skills
ln -s ../../.agents/skills/executable-specs .claude/skills/executable-specs
git add .gitmodules .agents/skills/executable-specs .claude/skills/executable-specs
git commit -m "Add the executable-specs skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/executable-specs
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/executable-specs
git add .agents/skills/executable-specs
git commit -m "Update the executable-specs skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/executable-specs .claude/skills/executable-specs
rm -rf .git/modules/.agents/skills/executable-specs
git commit -m "Remove the executable-specs skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been run: every command and rule the skill gives must have been used on a real spec.
