---
description: 'Rust public API, trait design, encapsulation, newtypes, generics, and dyn-compatibility guidelines.'
applyTo: '**/*.rs'
---

# Rust Public API and Trait Design

## 1. Traits and Intentional Implementation

- **Semantic justification for traits:** Implement standard traits (`Debug`,
  `Clone`, `Copy`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, `Hash`, `Display`,
  `Default`) only when they make direct sense for the domain model and type
  contract. Do not add `Copy` or other traits mechanically "just in case".
- **Conversion and collection traits:** Use `From` and `TryFrom` for predictable
  conversions between types (preferring `From` when conversion cannot fail),
  `AsRef` / `AsMut` / `Borrow` / `ToOwned` for borrowing and views, and
  `FromIterator`, `Extend`, and `IntoIterator` for types that behave like
  collections or sequences.
- **Custom traits and `dyn`-compatibility:** Design traits to be straightforward
  to implement and use; account for object safety (`dyn`-compatibility) when an
  interface may be used through `dyn Trait`, and use sealed traits where
  external implementations outside the crate must not be allowed.
- **Auto traits:** Rely on compiler-derived `Send` and `Sync` implementations;
  do not manually implement them.

## 2. Types, Signatures, and Encapsulation

- **Newtypes and function signatures:** Separate semantically distinct concepts
  (identifiers, units, domains, boundaries) into dedicated newtype structs
  rather than passing raw primitives or strings. Avoid ambiguous `bool`
  parameters in public signatures — replace them with explicit `enum`s or
  distinct methods.
- **Methods versus free functions:** Make an operation a method (`self`,
  `&self`, `&mut self`) when it has a natural receiver and state/context; keep
  free functions for operations without a dedicated receiver or symmetric
  combinators.
- **Encapsulation and invariant protection:** Keep fields of public structs
  private when direct access could break internal invariants or tie the public
  API to internal data layout; provide controlled constructors, builders, or
  accessor methods.
- **Generics and trait bounds:** Use generics and trait bounds for flexible,
  type-safe interfaces without burdening struct or function signatures with
  bounds that are only required by individual methods.
- **Builders:** Use builder patterns for complex object construction when
  multiple optional parameters or configuration steps make direct
  constructors difficult to use or maintain.
