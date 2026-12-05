# Coverage through the features

The features are complete when running them, against the capability as a black box, reaches every line of the
capability's own source. Measure it: it is the check that the stories are finished.

- **Measure the artifact the spec runs.** Build the capability with coverage instrumentation, hand that build to the
  spec as usual, and collect the profiles every process writes. Report against the capability's own source only: not
  dependencies, generated code or its tests. (neoc modules: `kit spec --coverage --no-bench`, through cargo-llvm-cov.)
- **Gate lines.** Hold line coverage through the features at the level the project sets, 100% where the toolchain can
  measure through the black box. Report regions or branches, but gate lines.
- **Read every missed line as a question.** Either a user can reach it, and a story is missing (add it), or no user
  can, and the code is not needed (remove it). Do not keep defensive branches nothing can reach, and do not test them
  from the spec by reaching inside.
- **Unit coverage is separate.** White-box unit tests may drive internals the surface cannot reach, and can be held to
  their own gate. They change with refactoring; the features do not.

## Pitfalls

- Coverage counts the capability's own lines, so keep dev-only code (schema printers, debug helpers) out of the build
  the spec runs, or out of the report.
- Generic code compiled once per type, and a line holding only an error path (Rust's `}?;`), can show as missed even
  when the behaviour is specified. Prefer non-generic helpers and expressions that put the success path on the line.
- Use the per-line, per-instantiation view the tool gives when the summary disagrees with what you expect.
