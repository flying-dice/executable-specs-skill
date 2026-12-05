# Steps

The step code turns a scenario into calls on the capability's public surface and judges what comes back. It is the
only code that knows how to reach the capability, and it reaches it only from outside.

## The capability is handed in

The spec does not build, locate or start the capability itself: whatever runs the spec (a script, a make target, CI,
a kit image) hands it over, usually through environment variables:

- the artifact under test: `SPEC_LIBRARY=…/neoc-simd_json.so`, `SPEC_BINARY=…/mytool`, `SPEC_URL=http://…`;
- the tools it runs in, when it needs a host: `NEOC=…/neoc`, a browser, a database URL;
- optional inputs that switch on extra scenarios, such as a bench report for `@performance`.

This keeps the same spec runnable against a local build, a container, a release archive or a deployed environment.
When a variable is missing, fail at once with a message that names the one command that runs the spec properly.

## Black box

- Drive the surface a user drives: import the built library, run the binary, send the request, click the page. Do not
  link the capability's source into the steps, call internal functions, or read its database or files behind it.
- Control time, randomness, the network and other dependencies through the capability's own configuration (a flag,
  an environment variable, a URL to a stub it is pointed at), not by patching its internals.
- Each scenario starts from nothing it did not set up: its own scratch folder, data and process. Scenarios must pass
  in any order and alone.

## Judging results

- **Independent oracle.** Check output with something other than the capability: compare JSON with a separate parser,
  files with the filesystem, a response with a plain HTTP client. Never round-trip through the code under test to
  decide whether it is right.
- Compare values in the medium where their differences show (a Luau `nil` and a null sentinel differ only in Luau).
- Make failures readable: flatten multi-line errors to one line before comparing, and print what was expected and
  what came back.

## Keeping steps honest

- **Prove each new step can fail.** Break the expectation once (change the expected value, or the capability), see
  the scenario fail with a useful message, and put it back.
- Undefined, pending and skipped steps fail the run (see ci.md). A step body that does nothing is a lie.
- Keep step code small and boring. When it grows logic of its own (parsing, retries, waiting), that logic needs to be
  right too: keep it in plain helpers with obvious behaviour.
- A flaky scenario is a broken scenario: find the race or the shared state and fix it. Do not retry until green.
