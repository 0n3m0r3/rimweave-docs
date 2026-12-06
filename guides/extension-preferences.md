---
title: Read extension preferences
description: Read a provider's declared preference for a target and context, keeping explicit values distinct from missing information.
---

# Read extension preferences

A work-planning mod wants to display whether a colonist prefers outdoor work
during the night shift. Two mods supply answers from their own worker profiles.
The planner needs to know which mod supplied an answer and whether it explicitly
said “no” or had no information for that shift.

RimWeave's preference contracts build on the [shared contribution contracts](../concepts/contributions.md).
Providers own their data, persistence and interpretation of the context.
Consumers decide how to use the answer in a display or gameplay rule.

## Agree on a preference and context

A source implements `IPreference<TTarget, TContext, TValue>` and exposes
contribution metadata with a provider-assigned `ContributionId`. Cooperating
mods agree on two vocabulary keys and on the types and meaning of the context
and value:

- `PreferenceKey` names the question, such as `OutdoorWork`.
- `PreferenceContextKey` names how to interpret the supplied context, such as
  `WorkShift`. The context value can then specify a day or night shift.

Both keys use an invariant lowercase namespace and a case-sensitive local
name. Mods define and share these keys without a registration step. Several
providers can use the same keys while declaring their own contribution identities.

Read on the owning domain's thread. Keep metadata, target and key access and
`Read(context)` passive. Reuse the same `PreferenceReading<TValue>` instance
for repeated reads of unchanged data in the same context. Leave owner data and
simulation randomness untouched.

## Read from an exact source or a supplied scope

When you already hold the provider instance, call
`PreferenceOperations.Read(source, target, preference, contextKey, context)`.
It checks readable metadata, both keys, a declared identity and the exact
target reference before passing the context unchanged to the provider.
Validation failures report `InvalidMetadata`, `PreferenceMismatch`,
`ContextMismatch`, `MissingIdentity`, `TargetUnavailable` or `TargetMismatch`
with no provider reading.

When you have a collection of sources, call the overload that takes
`candidates` and an optional `contributionId`. Supply the authoritative
sources for your query. RimWeave enumerates the collection once and matches
the target by reference, both keys and the identity if supplied.

| Lookup status | Meaning |
| --- | --- |
| `NotPresent` | No source matched. |
| `Ambiguous` | Several distinct sources matched. Repeated references count once, and list order never selects a winner. |
| `InvalidMetadata` | A source in the supplied scope has unreadable saved metadata. This takes precedence over valid matches, even with an identity filter. |
| `Found` | One source matched. Inspect the read outcome separately. For example, a match without an identity filter can still fail with `MissingIdentity`. |

Only `Found` proceeds to exact-source validation. After a successful
validation, the result retains the original provider reading and its
attribution. Provider exceptions propagate to the caller.

| Provider reading | Meaning |
| --- | --- |
| `Available` | The provider explicitly supplied a value. `TryGetValue` succeeds even for `false` or zero. |
| `Unknown` | The provider has no declared answer for the context. |
| `ProviderUnavailable` | The provider or its data cannot currently be read. |
| `Invalid` | The supplied context or underlying data is invalid for this read. |

Use the status when `TryGetValue` returns false so that absent or unusable
information stays distinct from a declared value.

## Display a night-shift preference

In this example, the target is the worker profile object that the two mods
share for a colonist. Each source caches its night-shift answer and returns
`Unknown` for the day shift. The planner checks for conflicting sources, then
reads the provider chosen in its settings and displays its answer.

```csharp
using System;
using RimWeave.Contributions;
using RimWeave.Preferences;

var profile = new WorkerProfile("Mira");
var chosenId = new ContributionId("example.colonyplanner", "outdoor-work");
var configured = new OutdoorWorkPreference(profile, chosenId, prefersOutdoorsAtNight: false);
var peer = new OutdoorWorkPreference(
    profile, new ContributionId("example.shiftplanner", "outdoor-work"),
    prefersOutdoorsAtNight: true);
IPreference<WorkerProfile, WorkShift, bool>[] sources = [configured, peer];

var lookup = PreferenceOperations.Read(
    sources, profile, OutdoorWorkPreference.OutdoorWork, OutdoorWorkPreference.Shift,
    WorkShift.Night);
Console.WriteLine(lookup.Lookup.Status); // Ambiguous

var selected = PreferenceOperations.Read(
    sources, profile, OutdoorWorkPreference.OutdoorWork, OutdoorWorkPreference.Shift,
    WorkShift.Night, contributionId: chosenId);
if (selected.Reading is { } result)
{
    if (result.Reading is { } reading && reading.TryGetValue(out bool prefersOutdoors))
    {
        var choice = prefersOutdoors ? "prefers" : "does not prefer";
        Console.WriteLine($"{profile.Name} {choice} outdoor work at night.");
    }
    else
    {
        Console.WriteLine($"Night-shift preference: {result.Status}");
    }
}
else
{
    Console.WriteLine($"Preference lookup: {selected.Lookup.Status}");
}

var daytime = PreferenceOperations.Read(
    configured, profile, OutdoorWorkPreference.OutdoorWork, OutdoorWorkPreference.Shift,
    WorkShift.Day);
Console.WriteLine(daytime.Status); // Unknown

sealed record WorkerProfile(string Name);

enum WorkShift { Day, Night }

sealed class OutdoorWorkPreference : IPreference<WorkerProfile, WorkShift, bool>
{
    public static readonly PreferenceKey OutdoorWork = new("example.work", "OutdoorWork");
    public static readonly PreferenceContextKey Shift = new("example.work", "WorkShift");
    private readonly PreferenceReading<bool> _nightReading;

    public OutdoorWorkPreference(
        WorkerProfile target, ContributionId identity, bool prefersOutdoorsAtNight)
    {
        Target = target;
        Metadata.AssignIdentity(identity);
        _nightReading = PreferenceReading<bool>.Available(prefersOutdoorsAtNight);
    }

    public WorkerProfile Target { get; }
    public ContributionMetadata Metadata { get; } = new();
    public PreferenceKey Preference => OutdoorWork;
    public PreferenceContextKey ContextKey => Shift;

    public PreferenceReading<bool> Read(WorkShift context) => context switch
    {
        WorkShift.Night => _nightReading,
        WorkShift.Day => PreferenceReading<bool>.Unknown,
        _ => PreferenceReading<bool>.Invalid
    };
}
```

The selected source explicitly supplies `false` at night. The same source
reports `Unknown` during the day, so the planner has no day-shift answer.

## Preview boundary

This guide covers the shared `RimWeave.Preferences` contracts ahead of their
inclusion in the generated API snapshot. The standalone contract tests exercise
passive reads, attribution, context and target matching, explicit unavailable
states and scoped resolution without game assemblies. The example uses an
extension-owned profile and does not require a native pawn adapter.
