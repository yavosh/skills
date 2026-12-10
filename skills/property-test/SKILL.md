---
name: property-test
description: >-
  Test functional correctness of code against properties across generated inputs.
  Use for property-based tests, invariants, round-trip tests, and Ephyra tests.
  Produce repeatable implementation tests and a report of their limits.
  For formal models and proofs, use formal-verify instead.
  Invoke as $property-test or /yavosh:property-test [target].
---

# property-test

Test the real implementation against its behavioral contract. Generated tests
complement formal verification but do not prove correctness.

## 1. Choose the target and properties

- Work on the user's requested component. Without a target, propose a ranked
  list of suitable components and their properties. Do not change code yet.
- Read existing tests, specifications, and repository instructions.
- Derive properties from the intended behavior, not just the implementation.
  Examples: sorting preserves elements, an encode/decode round trip preserves
  values, and dividing a batch into smaller batches preserves the result.
- Keep testing local, using synthetic data and isolated fixtures. Focus on
  functional correctness, not security vulnerability discovery or exploitation.

## 2. Choose the framework

- Use the project's existing property-based testing framework when it fits.
- For Rust, consider [Ephyra](https://github.com/datadog-labs/ephyra).
  Use Ephyra when the user requests it, including for non-Rust projects with
  a suitable local test adapter.
- Ephyra is experimental. Check the upstream library documentation and version
  before adding it. Pin the dependency using the project's conventions.
- Do not introduce a second language or framework solely to use Ephyra if
  the existing framework is sufficient and the user did not request Ephyra.

## 3. Write and run the tests

- Separate input generation from the property. Review the property against
  the specification independently of the generator.
- Test ordinary values, boundary values, and combinations allowed by the
  contract. Use explicit test counts or time budgets.
- Keep the property independent of the implementation where possible.
  Use a simple reference calculation or compare equivalent operations.
- Verify the property with a known correct output and a deliberately incorrect
  output. Use a local faulty stub if necessary.
- Run the generated tests locally. For ordinary functional discrepancies,
  preserve the smallest failing example as a deterministic regression test.
- Preserve the generator, property, framework version, and seed or input
  needed to repeat the test. Do not rely on a seed alone if the generator changes.
- Fix confirmed functional bugs only when the user requested fixes. Run the
  new tests and the existing suite after any fix.

### Ephyra

- Add `ephyra` as a Rust development dependency. Use `#[ephyra::test]` on
  property functions that accept generated inputs and return `bool`.
- Run a named property with a bounded test count:

  ```sh
  EPHYRA_TESTS=100 cargo test property_name
  ```

- Review generators against the contract. Refine them if valid domain cases
  are missing, without changing the property's expected behavior.
- For a functional discrepancy, preserve the minimized concrete input. Ephyra
  also prints a replay command for generated cases (`EPHYRA_REPLAY`). Replay
  depends on an unchanged generator. Retain relevant functional regression
  inputs in the project's tests.
- Check the [upstream usage guide](https://github.com/datadog-labs/ephyra#using)
  for the installed version's API and runner settings.

## 4. Deliver

- Keep the tests with the project's existing test suite.
- Report the target, properties, test counts, results, and command to rerun.
- Distinguish a tested property from a proved property. Report any untested
  assumptions and limitations; a passing test run is not a proof.
- When formal proof is required, use `formal-verify` on the same behavioral
  contract. Keep implementation tests and model checks independently runnable.
