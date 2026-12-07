---
title: Coordinate extension locks
description: Describe provider-owned locks and route targeted release requests without a central registry or permission engine.
---

# Coordinate extension locks

Two mods both hold a lock on the same garment or attachment: one checks a brass
key and the other enforces its own timer. A caller wants to ask only the first
mod to release its lock for a given actor and proposed means, without disturbing
the second lock or letting RimWeave invent release permissions.

Native `Pawn_ApparelTracker` stores one shared boolean flag per garment and does
not attribute requests to providers; see [understand native apparel locks](native-apparel-locks.md).
RimWeave's lock contracts add a thin, domain-independent protocol on top of the
[shared contribution contracts](../concepts/contributions.md) while leaving lock
state, persistence, keys and authorization rules entirely with each extension.

For the link between a subject and its support, see
[describe extension attachments](extension-attachments.md).

## Keep state and rules with each provider

Each cooperating lock implements `ILock<TTarget, TActor>`, which extends
<xref:RimWeave.Contributions.IContribution>. Its provider owns:

- the lock's identity and metadata in <xref:RimWeave.Contributions.ContributionMetadata> (`OwnerId` and case-sensitive `LocalId`);
- the current `Target` reference and passive `State` (`Locked`, `Unlocked`, `TargetUnavailable` or `ProviderUnavailable`);
- the release policy implemented in `TryRelease`, including any key check, delay, authorization or resource consumption.

Reading `Metadata`, `Target` and `State` must stay passive. RimWeave keeps no
central lock registry, installs no locks automatically and never touches native
`Pawn_ApparelTracker.Lock` or `Unlock`.

## Describe a proposed release means without a key catalog

Cooperating mods describe a key, tool or intervention using `LockReleaseMeans`
and `LockReleaseMeansType`:

- `LockReleaseMeansType` pairs a lowercase-normalized `NamespaceId` with a
  case-sensitive `LocalId`, with no central registration step.
- `LockReleaseMeans` adds an optional, opaque, case-sensitive `Reference`
  preserved verbatim.

RimWeave never resolves, validates for existence or consumes a proposed means.
If a provider refuses release, RimWeave alters no key or resource.

## Route a targeted release request

Create a `LockReleaseRequest<TTarget, TActor>` naming the exact target instance,
the target `ContributionId`, the requesting actor and the proposed
`LockReleaseMeans`.

Then call `LockOperations.RequestRelease`:

- **From a caller-supplied scope** (`IEnumerable<TLock>`): RimWeave resolves
  `request.LockId` through <xref:RimWeave.Contributions.ContributionResolver>.
  Repeated references to the same lock instance count once, distinct instances
  remain ambiguous, and any unreadable metadata in the scope stops the lookup
  with `InvalidMetadata`. Unless the lookup status is `Found`, `Release` is null
  and no provider is invoked. Independent peer locks in the same scope are never
  called.
- **On one exact lock instance** (`ILock<TTarget, TActor>`): RimWeave checks
  reentrancy, readable metadata, matching identity, target reference identity
  (never provider value equality) and current state before calling `TryRelease`.

| Status | Meaning | Was `TryRelease` invoked? |
| --- | --- | --- |
| `Released` | Provider returned `Released` and the lock now reports `Unlocked`. | Yes |
| `Denied` | Provider refused under its own rules; RimWeave consumed nothing. | Yes |
| `UnsupportedMeans` | Provider reported that the proposed means is unsupported. | Yes |
| `StillLocked` | Provider returned `Released`, but the lock still reports `Locked`. | Yes |
| `AlreadyUnlocked` | The lock was already `Unlocked` before the call. | No |
| `AlreadyReleasing` | A release call for this exact lock instance is already in progress. | No |
| `InvalidMetadata` | Saved metadata on the lock has a `LoadError`. | No |
| `IdentityMismatch` | The lock's identity is absent or differs from `request.LockId`. | No |
| `TargetMismatch` | The lock refers to a different target instance than `request.Target`. | No |
| `TargetUnavailable` | The target is missing, destroyed or null while `Locked`, or became unavailable. | Only if reported during `TryRelease` |
| `ProviderUnavailable` | The owning provider is unavailable; no release permission is invented. | Only if reported during `TryRelease` |

## Reentrancy, exceptions and missing targets

A nested release call targeting the same lock instance returns `AlreadyReleasing`
without re-entering its provider, while nested calls targeting another
independent lock still run normally. Provider exceptions propagate unchanged and
always release the temporary reentrancy guard; RimWeave performs no rollback.

When a support disappears (`TargetUnavailable` or a null target on a `Locked`
instance) or a provider disappears (`ProviderUnavailable` or unreadable saved
metadata), RimWeave signals that state explicitly and never invents a release
permission.

## Verified boundary

Forty-four standalone contract test cases in `RimWeave.Contracts.Tests` verify
`RimWeave.Locks` in Release configuration on .NET 10 without game assemblies
(152 total standalone contract tests passing in CI on framework commit `99f7401`),
covering separate equipment and attachment consumer types, independent peer
locks, non-consumption on refusal, reentrancy, exceptions and unavailable
targets, providers or metadata.

Full-solution compilation against RimWorld 1.7 assemblies, generated API
reference export for `RimWeave.Locks`, native 1.7 `ThingComp`/save lifecycle
verification and provider-removal migration procedures remain pending and are
not certified by this page.
