---
title: Recognize repeated deliveries of a fact
description: Share a stable identity for a fact so independent mods can recognize replays in any delivery order.
---

# Recognize repeated deliveries of a fact

A training mod reports two completed drills during the same game tick. A
journal mod records the drills, and a progress mod counts them. If the training
mod delivers one completion again, each consumer needs to recognize the replay
while still handling both drills from that tick.

The `RimWeave.Occurrences` contracts let the source describe each completion
with an immutable `FactOccurrence`. Cooperating mods arrange delivery and
decide which effects to apply. This guide describes a framework increment
newer than the generated API snapshot.

## Give each fact a stable identity

A complete `OccurrenceKey` compares four values.

1. `ActivityId` is the `ContributionId` of the activity the fact concerns.
   Use an activity identity that distinguishes sessions when consumers keep
   their keys across multiple sessions.
2. `FactType` is the kind of fact, such as `DrillCompleted` in the
   `example.training` vocabulary. Cooperating mods agree on the meaning of
   that pair.
3. `SourceId` is the `ContributionId` of the source assigning the
   occurrence ID.
4. `OccurrenceId` is an opaque string assigned by that source. Within the
   same activity, fact type and source, reuse it for a replay and assign a
   distinct value to each distinct fact. A source may combine a tick and its own
   sequence number to distinguish facts reported during one tick.

The fact type's vocabulary namespace and the owner IDs in the activity and
source identities are normalized to invariant lowercase. Local names and the
occurrence ID are case-sensitive. Supplied identifiers must be nonblank and
have no surrounding whitespace. See [contribution identity](../concepts/contributions.md).

An optional origin describes the cause. The origin's
source reference can identify the equipment that triggered a drill, while
`SourceId` identifies the provider that assigns completion IDs. Origin is
preserved when supplied and does not participate in key equality. See
[cause and source references](../concepts/origins.md).

## Let each consumer decide what to do

Compare complete keys by value, even when the deliveries arrive in different
orders or contain separately constructed observations. Each consumer keeps
its own set of processed keys for each effect it deduplicates.

When any of the four identity components is missing, supply `null` for that
component. The occurrence retains the available data and has a null `Key`.
Two null keys provide no evidence of a replay. A consumer might display an
incomplete delivery for inspection or defer an effect that requires a
stable identity for replay detection.

## Record drills and count progress

This C# example shows two consumers receiving the same reports in different
orders. The journal keeps an incomplete report for inspection. The progress
counter only counts reports with a complete key.

```csharp
using System;
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.Occurrences;

var activity = new ContributionId("example.training", "Session17");
var completed = new FactType("example.training", "DrillCompleted");
var source = new ContributionId("example.training", "DrillReporter");
var origin = new ContributionOrigin(
    new ContributionOriginType("example.training", "EquipmentSignal"), "target/3");

var first = new FactOccurrence(activity, completed, source, "24000/1", origin);
var second = new FactOccurrence(activity, completed, source, "24000/2", origin);
var replay = new FactOccurrence(activity, completed, source, "24000/1");
var incomplete = new FactOccurrence(activity, completed, source, occurrenceId: null);

var journalKeys = new HashSet<OccurrenceKey>();
var journalEntries = new List<FactOccurrence>();
var progressKeys = new HashSet<OccurrenceKey>();
var progress = 0;

void RecordInJournal(FactOccurrence fact)
{
    if (fact.Key is not { } key || journalKeys.Add(key))
        journalEntries.Add(fact);
}

void CountProgress(FactOccurrence fact)
{
    if (fact.Key is { } key && progressKeys.Add(key))
        progress++;
}

foreach (var fact in new[] { first, second, replay, incomplete })
    RecordInJournal(fact);

foreach (var fact in new[] { second, replay, incomplete, first })
    CountProgress(fact);

Console.WriteLine($"Journal entries: {journalEntries.Count}"); // 3
Console.WriteLine($"Counted drills: {progress}"); // 2
```

These sets last for the lifetime of the consumers in the example. To recognize
a replay after reloading a colony, save the four key components alongside the
consumer's own state. On load, construct a `FactOccurrence` from each saved
set of components and use its `Key` to rebuild the consumer's set. RimWeave
supplies the value contracts without storing those sets or subscribing to
game events.
