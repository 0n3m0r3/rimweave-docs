---
title: Share provider-supplied history facts
description: Describe a fact with its origin, participants, outcomes and observer, and recognize repeated reports within a consumer's history scope.
---

# Share provider-supplied history facts

A workshop mod completes a generator repair. Its work report supplies the
mechanic, the generator and the result. A colony journal wants to keep that
report and recognize it if the workshop mod sends it again. A report supplied
from an inspector's perspective can describe the same job with different
details.

The `RimWeave.History` contracts let mods exchange those descriptions. A
`HistoryEntry` is an immutable snapshot. The provider collects the facts it
can report, and the consumer owns delivery, storage, saving, loading and
presentation. Creating an entry does not publish an event, resolve a game
reference or change the colony.

## Capture the details the provider has

| Field | What the provider supplies |
| --- | --- |
| `Fact` | A required <xref:RimWeave.Contributions.ContributionId> with the provider's identifier and its local fact key, such as `generator-repair`. |
| `Origin` | An optional <xref:RimWeave.Contributions.ContributionOrigin> describing the cause and, when available, a source reference. An omitted origin stays null. An explicitly declared `ContributionOriginType.Unknown` stays unknown. |
| `Context` | An optional `HistoryContext` with a reported tick and an optional opaque reference, such as a map identifier. Tick zero is valid. Use null for an omitted tick. |
| `ObserverReference` | An optional opaque reference identifying the perspective represented by this report. Add the observer to the participants only if the provider also reports a role for that observer. |
| `Participants` | `HistoryParticipant` values pairing provider-defined roles with opaque references. One reference can appear in several roles. |
| `Outcomes` | `HistoryOutcome` values with provider-defined kinds and optional result references. An empty list means the provider supplied no outcomes. |

Use the vocabulary and reference format agreed on by cooperating mods. Roles,
outcome kinds and opaque references preserve case. Supplied strings must be
nonblank and have no surrounding whitespace. Participant and outcome
collections accept omission and reject null elements. The entry copies both
collections in their supplied order, so later changes to the input collections
leave the snapshot intact. Constructed entries can be read concurrently.

## Recognize repeated reports in one scope

`HistoryEntry.SourceKey` is available when the origin supplies a source
reference. A `HistorySourceKey` compares the fact identity, source reference
and observer reference. The provider identifier in the fact is normalized to
invariant lowercase. The local fact key and both opaque references use
case-sensitive comparison. An omitted observer matches only another omitted
observer.

Choose the history scope in the consumer, such as a single colony journal.
Within that scope, the provider should reuse the same source reference when
reporting the same record again and use a distinct reference for a different
record with the same fact and perspective. Origin type, context, participants
and outcomes are outside the key. A match lets the consumer decide whether to
keep the earlier report, replace it or handle both payloads. A report without
a source key needs a consumer policy for unkeyed entries.

## Keep the first report from each perspective

This example uses one in-memory journal. The workshop mod supplies a stable
identifier for the repair job and opaque identifiers for the people, map and
generator. The mechanic reports the completed repair. The inspector reports
seeing the generator running. The journal keeps the first keyed report from
each perspective and accepts unkeyed reports without deduplication.

```csharp
using System;
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.History;

var fact = new ContributionId("example.workshop", "generator-repair");
var origin = new ContributionOrigin(
    new ContributionOriginType("example.workshop", "repair-job"),
    sourceReference: "WorkOrder:1842");

HistoryEntry MechanicReport() => new(
    fact,
    origin,
    context: new HistoryContext(12480, "Map:7"),
    observerReference: "Pawn:12",
    participants: new[]
    {
        new HistoryParticipant("Mechanic", "Pawn:12"),
        new HistoryParticipant("Equipment", "Thing:Generator42")
    },
    outcomes: new[] { new HistoryOutcome("RepairCompleted", "Thing:Generator42") });

var inspectorReport = new HistoryEntry(
    fact,
    origin,
    context: new HistoryContext(12510, "Map:7"),
    observerReference: "Pawn:21",
    participants: new[] { new HistoryParticipant("Equipment", "Thing:Generator42") },
    outcomes: new[] { new HistoryOutcome("RunningObserved", "Thing:Generator42") });

var journal = new List<HistoryEntry>();
var seenSources = new HashSet<HistorySourceKey>();

bool Append(HistoryEntry entry)
{
    if (entry.SourceKey is { } key && !seenSources.Add(key))
        return false;

    journal.Add(entry);
    return true;
}

Console.WriteLine(Append(MechanicReport()));   // True
Console.WriteLine(Append(MechanicReport()));   // False
Console.WriteLine(Append(inspectorReport));    // True
Console.WriteLine(journal.Count);              // 2
```

The mechanic's second snapshot has the same source key as the first. The
inspector's observer reference gives that report a distinct key, even though
both reports refer to the same job. The inspector appears only as the observer
because the provider supplied no participant role for that pawn.

## Check the contract

The standalone `RimWeave.Contracts.Tests` suite covers snapshot copying,
optional fields, validation, source-key equality and concurrent reads across
cultures without game assemblies. The history types in this preview guide
require a framework build that includes `RimWeave.History`. The current
[exported API snapshot](../compatibility/versions.md) predates these types.
