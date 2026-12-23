# Architecture

Results is one .NET library with no package dependencies at run time. It models an operation's outcome as a value, `Result<T>`, that is either a success or a failure. The [README](README.md) explains when to use it and documents the API.

## Parts

- **`Result<T>`**: an abstract record with two sealed cases, `Success` and `Failure`. It holds the combinators `Map`, `Bind` and `Match`, and their LINQ names.
- **`Result`**: the static factories, plus `Validate` and `Apply`.
- **`ResultAsync`**: the same combinators over `ValueTask<Result<T>>`.
- **`ResultSequence`**: `Sequence`, which turns a collection of results into a result of a collection. `Failures` says whether it stops at the first failure.
- **`Error`**: a category, a code and a message. `ErrorCode` and `ErrorMessage` are distinct types, so the two can't be swapped.
- **`Unit`**: the value of an operation that returns nothing.

## Tests

`tests/Results.Tests` holds unit tests, property tests that check the combinators' laws, and architecture tests. `tests/Architecture.Testing` holds the shared architecture rules.

## Design decisions

- **The hierarchy is closed.** The base constructor is `private protected`, so no other assembly can add a third case.
- **Each case implements the combinators.** They are abstract on the base, so a new case won't compile until it handles every one. One public method wraps each of them and checks its arguments.
- **A failure always has an error.** The factories enforce it, and the constructor is internal.
- **`Bind` stops and `Apply` accumulates.** Use `Bind` when a step needs the one before it, and `Apply` or `Sequence` when checks are independent.
- **A result doesn't expose its value.** You leave the type through `Match`, so both outcomes are handled.
- **Bugs and infrastructure faults throw.** A result carries only the outcomes the operation's own logic produces.
