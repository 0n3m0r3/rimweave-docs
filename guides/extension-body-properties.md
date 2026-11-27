---
title: Declare extension body properties
description: Share attributed measured properties, explicit scales and read-only value adapters without silent cross-scale comparison or inference.
---

# Declare extension body properties

One extension tracks a physical dimension in centimetres, another publishes a
relative tier, and a third adapts an existing numeric effect severity so a
renderer can read it without altering how health systems interpret that effect.
Each consumer needs to know what a number means, which scale it uses and which
provider declared it, without guessing from a name, texture or hit-point ratio.

Native getters cover RimWorld's own body size, health scale, part health and
part efficiency; see [read native body properties](native-body-properties.md).
RimWeave's measured property contracts add a thin, domain-independent protocol
on top of the [shared contribution contracts](../concepts/contributions.md)
while keeping property catalogs, unit definitions, conversions and gameplay
rules with each extension.

## Keep dimensions, scales and health separate

Each cooperating property source implements `IMeasuredProperty<TTarget>`, which
extends <xref:RimWeave.Contributions.IContribution>. Its provider owns:

- the provider's identity and optional provenance in
  <xref:RimWeave.Contributions.ContributionMetadata> (`Identity`, `Origin` and
  `LoadError`);
- the declared `PropertyKey` (`NamespaceId` normalized to invariant lowercase,
  case-sensitive `LocalId`), with no closed property catalog or registration
  step;
- the bound `Target` reference and passive `Read()` method returning a
  `MeasuredPropertyReading` that pairs a finite `double` value and a
  `MeasurementScale` atomically when available.

Reading `Metadata`, `Property`, `Target` and `Read()` must stay passive.
RimWeave keeps no central property registry, installs no default values and
never alters satisfaction, fertility, health or physical capacity when
installed alone.

## Document an existing value through a read-only adapter

An extension can implement `IMeasuredProperty<TTarget>` as a read-only adapter
over an existing numeric field or native severity without modifying owner
storage or reinterpreting that field for other systems:

- attach a <xref:RimWeave.Contributions.ContributionOrigin> in `Metadata` to
  record provenance;
- return `MeasuredPropertyReading.Available(existingValue, scale)` from `Read()`
  without writing back to the adapted object;
- retain any returned `MeasuredPropertyValue` as an immutable observation
  snapshot; later changes to proprietary storage do not mutate previously read
  snapshots.

## Keep unknown properties unknown

An undeclared property remains absent (`ContributionLookupStatus.NotPresent`),
and a source that cannot assert a value returns `MeasuredPropertyReading.Unknown`
(`PropertyReadStatus.Unknown` with a null `Value`). RimWeave never infers
biological nature, fertility, dimension or function from a part name, texture
path, health value or unrelated property key.

## Compare only matching properties on matching scales

`MeasuredPropertyValue` rejects `NaN` and infinite numbers, normalizes `-0.0`
to `0.0`, and intentionally implements neither `IComparable` nor ordering
operators. Call `PropertyOperations.Compare(left, right)` to compare two
observations explicitly:

- matching `Property` and matching `Scale` return `LessThan`, `Equal` or
  `GreaterThan` (`IsComparable == true`, `Ordering` in `-1`, `0`, `1`), even
  when the two observations came from different providers;
- different property keys return `IncompatibleProperty` (`IsComparable == false`,
  `Ordering == null`), even when both use the same scale (for example, body
  size and health scale on a multiplier scale);
- matching property keys on different scales return `IncompatibleScale` without
  performing any automatic unit conversion.

Extensions own any explicit conversion between scales.

## Read passively from a source or caller-supplied scope

Call `PropertyOperations.Read` in one of three forms:

- **On one exact source** (`Read(source, target, property)`): validates readable
  metadata, matching `PropertyKey`, present provider `Identity` and target
  reference identity (never provider value equality) before calling `Read()`.
- **From a caller-supplied scope by property** (`Read(candidates, target, property)`):
  enumerates `candidates` once through
  <xref:RimWeave.Contributions.ContributionResolver> rules. Repeated references
  count once, multiple distinct sources for the same property stay `Ambiguous`
  without picking by order, and any unreadable metadata in the scope stops the
  lookup with `InvalidMetadata`. Unless lookup status is `Found`, no provider's
  `Read()` is invoked.
- **From a caller-supplied scope by property and provider identity**
  (`Read(candidates, target, property, contributionId)`): disambiguates
  explicitly when multiple providers publish the same property on one target,
  reading only the selected provider.

| Status | Meaning | Was `Read()` invoked? |
| --- | --- | --- |
| `Available` | Finite value, declared scale and provider attribution observed. | Yes |
| `Unknown` | The source explicitly reported that the value is unknown. | Yes |
| `InvalidMetadata` | Saved metadata on the source has a `LoadError`. | No |
| `PropertyMismatch` | The source declares a different `PropertyKey` than requested. | No |
| `MissingIdentity` | Metadata is readable, but no provider `Identity` is assigned. | No |
| `TargetMismatch` | The source is bound to a different target instance than requested. | No |
| `TargetUnavailable` | Target is detached (`null`) or reported unavailable; detached sources never emit a value. | Yes (if target is null or matching) |
| `ProviderUnavailable` | The owning provider or adapted storage cannot currently be read. | Yes |

## Verified boundary

Seventy-one standalone contract test cases in `RimWeave.Contracts.Tests` verify
`RimWeave.Properties` in Release configuration on .NET 10 without game
assemblies (223 total standalone contract tests passing in CI on framework
commit `a315933`), covering extension-owned part properties, a read-only
adapter over proprietary storage, non-inference from names or textures,
explicit cross-scale and cross-property refusal, non-finite rejection,
single-pass scoped resolution, multi-provider disambiguation and unavailable
targets, providers or metadata.

Full-solution compilation against RimWorld 1.7 assemblies, generated API
reference export for `RimWeave.Properties` and native 1.7 part/adapter
integrations remain pending and are not certified by this page.
