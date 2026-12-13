---
title: Read participant progress
description: Display each participant's current step from provider-owned observations, including timing and interruptions.
---

# Read participant progress

Two pawns are taking part in a training session. One is warming up while the
other is already practising. A panel opened partway through the session needs
to show each pawn's current step. If one pawn's step is interrupted, the other
pawn's row should still show its own progress.

The training mod owns the session and records observations using the contracts
in `RimWeave.Progress`. A panel reads the observations it receives. The same
read works whether the panel was open when the session began or opened later.

## Capture one participant's current step

Create a `ParticipantProgressSnapshot` from values already determined by the
provider. Use a <xref:RimWeave.Contributions.ContributionId> to attribute the
observation. Choose stable identifiers for the activity instance, the
participant within that activity and the provider's step. All three are
case-sensitive and must be nonblank, with no surrounding whitespace.

Supply a `ProgressTiming` with the step's start tick and the observation tick
from the same clock. The start must be nonnegative and the observation must be
at or after the start. The expected duration is a nonnegative estimate in
ticks. Use zero for an instantaneous step and omit the duration when unknown.
An observation can still be valid after the estimate has elapsed.

Supply `Fraction` only when the provider has a finite value between 0 and 1
inclusive. It can be reported even without a duration estimate. A missing
fraction stays unknown, and a reported fraction of 1 carries no completion
guarantee. Set `IsInterrupted` when the provider reports that this participant's
step was interrupted. Publish a new immutable snapshot when the observed state
changes. Previously read snapshots keep their original values.

## Read from the current observations

Pass a collection that stays stable during the call to
`ParticipantProgressLookup.Read`, along with the exact activity and participant
identifiers. The lookup walks the collection once and retains no state. The
caller chooses the scope and supplies current observations. The provider owns
advancement and any persistence of the activity.

| Status | Meaning | Snapshot |
| --- | --- | --- |
| `Found` | Exactly one distinct snapshot matches both identifiers. | The original observation, including any interruption. |
| `NotPresent` | No supplied snapshot matches both identifiers. | `null` |
| `Ambiguous` | Several distinct snapshots match both identifiers. | `null` |

A repeated reference to the same snapshot counts once. Separate snapshots
count separately even if their values are equal. The lookup does not choose by
provider, step, timestamp, interruption state or order. If a provider keeps a
history, pass only its current observations to a panel that needs current
state. The panel can then call again with fresh observations on its next refresh.

## Show a training session in a panel

Here the training mod keeps one current snapshot per participant for a single
session. The ticks and fractions stand in for values observed by the mod during
the session. The panel reads both rows when it opens, then reads them again
after the mod reports an interruption for one pawn.

```csharp
using System;
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.Progress;

const string session = "training-session-17";
var provider = new ContributionId("example.training", "movement");
var current = new Dictionary<string, ParticipantProgressSnapshot>(StringComparer.Ordinal)
{
    ["pawn-alex"] = new ParticipantProgressSnapshot(
        provider, session, "pawn-alex", "warm-up",
        new ProgressTiming(100, 130, expectedDurationTicks: 50), fraction: 0.6),
    ["pawn-sam"] = new ParticipantProgressSnapshot(
        provider, session, "pawn-sam", "practice", new ProgressTiming(115, 130))
};

// The panel opens after both pawns have started.
Console.WriteLine(DescribeRow(current.Values, session, "pawn-alex")); // warm-up at 60 %
Console.WriteLine(DescribeRow(current.Values, session, "pawn-sam"));  // practice (progress unknown)

// The provider replaces Alex's current observation between panel refreshes.
var earlierAlex = current["pawn-alex"];
current["pawn-alex"] = new ParticipantProgressSnapshot(
    provider, session, "pawn-alex", earlierAlex.StepId,
    new ProgressTiming(100, 140, expectedDurationTicks: 50),
    fraction: 0.8, isInterrupted: true);

Console.WriteLine(DescribeRow(current.Values, session, "pawn-alex")); // warm-up (interrupted)
Console.WriteLine(DescribeRow(current.Values, session, "pawn-sam"));  // practice (progress unknown)

static string DescribeRow(
    IEnumerable<ParticipantProgressSnapshot> snapshots, string activityId, string participantId)
{
    var result = ParticipantProgressLookup.Read(snapshots, activityId, participantId);
    if (result.Snapshot is { } snapshot)
    {
        if (snapshot.IsInterrupted)
            return $"{snapshot.StepId} (interrupted)";
        return snapshot.Fraction is double fraction
            ? FormattableString.Invariant($"{snapshot.StepId} at {fraction:P0}")
            : $"{snapshot.StepId} (progress unknown)";
    }

    return result.Status == ParticipantProgressLookupStatus.Ambiguous
        ? "Multiple progress reports"
        : "No progress reported";
}
```

The standalone contract tests cover late reads, independent steps and
interruptions, unknown progress, and ambiguity without game assemblies. The
example uses a console display so the same read can be tried without a RimWorld
panel. The training mod supplies its own game hooks and UI.
