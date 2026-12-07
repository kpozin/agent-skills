---
name: type-driven-design
description: Use when designing, implementing, or refactoring production code, especially public contracts, boundary schemas, domain types, typed failures, or state-dependent workflows.
---

# type-driven-design

For every new feature or component, design its contracts and state model before implementation. Define the stable boundary, inputs, outputs, failures, invariants, states, and legal transitions before writing handlers or internal control flow.

If the component is genuinely stateless, make that explicit instead of inventing a state machine.

## Define the boundary first

Identify the outermost stable boundary affected by the change: an exported API, trait, command, endpoint, event, configuration schema, storage format, or wire format. For internal work, use the relevant module boundary.

Preserve the existing contract unless the requirements demand a change. Before implementation, define the affected:

- Signatures and schemas.
- Domain input and output types.
- Expected failure variants.
- Preconditions, postconditions, invariants, and side effects.
- Compatibility and versioning constraints.

**Parse, don't validate.** Convert untrusted input once at the boundary: `Raw -> Result<DomainType, ParseError>`. Do not return a boolean and keep passing the raw value. When practical, derive runtime schemas and static types from one source of truth.

## Design the state machine first

For every new feature or component, identify its state model before implementation. When behavior depends on lifecycle state, ordering, retries, or illegal transitions, define an explicit state machine before handlers and callbacks.

Define:

- States and state-specific data.
- Commands or events.
- Legal transitions and guards.
- Typed transition failures.
- Effects produced by transitions.
- Terminal states.
- Retry, idempotency, and concurrency behavior when relevant.

Represent each state as a closed variant containing only data valid in that state. Make transition functions accept legal source states and return explicit destination states or typed failures.

Prefer a central, explicit state machine over callback chains that encode control flow implicitly. Do not make callback ordering, boolean flags, nullable fields, or a generic `setState` API the source of truth. Callbacks and event handlers may translate external events into commands or execute effects, but the state machine should define what transitions are legal.

Use a transition table when it clarifies the design:

```text
Source | Command/Event | Guard | Destination | Failure | Effects
```

## Model expected failures in types

Expected failures are part of the contract. Return them as structured values through a `Result`-like type or typed effect error channel. Reserve exceptions, panics, and assertions for defects and broken internal invariants.

Use tagged or discriminated error types that callers can handle exhaustively. Avoid stringly typed error channels.

For TypeScript, prefer existing project abstractions when they are adequate. If choosing a library:

- Use `Effect` (the `effect` package) for substantial effectful workflows that benefit from typed errors, dependency requirements, structured concurrency, cancellation, or resource management.
- Use `better-result` for a lighter-weight `Result<T, E>` model with typed errors and sequential composition.

Do not introduce a large abstraction solely to wrap a trivial local operation.

## Type rules

- Use a domain type when values with the same primitive representation are not interchangeable, or when a value must satisfy invariants before use.
- Preserve refinements already established by another parser; compose schemas or brands instead of discarding them.
- Make invalid states and illegal transitions unrepresentable when the type system can express them. Prefer compile-time rejection over runtime guards or unit tests.
- Use runtime checks at dynamic boundaries and tests for behavior or invariants that types cannot enforce.
- Match closed variants exhaustively. Avoid defaults that hide newly added cases.
- Add types only when they enforce a real distinction.

## Implement inward

For a new feature or component, do not start implementation until the contract and state model are defined.

1. Inspect the current boundary and compatibility requirements.
2. Define the affected interfaces, schemas, domain types, errors, states, and transitions.
3. Encode illegal states and transitions in the types first. Add runtime tests for parsing, boundary rejection, and behavior that remains dynamic.
4. Implement boundary parsing, then domain behavior, then private helpers.
5. Verify the implementation against the contract. If implementation discoveries change the design, update the design rather than leaving the contract implicit.

Test rejected inputs, error variants, invariants, serialization compatibility, and compile-time rejections where the language supports them.
