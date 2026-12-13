---
title: Collect witness reports
description: Share reports of presence, line of sight and perception, and preserve disagreements between providers.
---

# Collect witness reports

A colony journal mod wants to record whether a pawn noticed a meeting. One
provider reports that the pawn was in the room with a clear line of sight and
slept through the meeting. Another provider records that the same pawn responded
to a speaker. The journal needs both reports and their sources so it can show
the disagreement.

This guide covers the preview `RimWeave.Observations` contract. Its types
require a framework build that includes that namespace. The generated API
reference still describes the [exported framework revision](../compatibility/versions.md).

## Describe what each provider reported

An `Observation` represents one provider's report at one moment. The provider
supplies three independent flags.

- `IsPresent` records presence in the evaluated context.
- `HasLineOfSight` records whether the observer had a clear line of sight to the subject.
- `HasPerceived` records whether the observer perceived the subject through any means the provider reported.

Each flag can be `true`, `false` or `null` (unknown). A sleeping pawn can
have a clear line of sight and still have `HasPerceived = false`. A pawn that
heard the speaker can have `HasPerceived = true` with `HasLineOfSight = false`.
When a provider only checked line of sight, leave perception unset.

`ObserverReference`, `SubjectReference` and `ContextReference` can name the
pawn, meeting and room. Cooperating mods agree on the meaning of these optional
strings and on the clock used by the optional `Tick`. A supplied reference must
be nonblank and have no surrounding whitespace. RimWeave treats the references
as opaque strings.

Supply a <xref:RimWeave.Contributions.ContributionMetadata> object for every
report. Its optional `Identity` names the contribution and its optional
`Origin` describes how the provider obtained the information. For example,
`Origin.SourceReference` can point to the provider's recorded check, while
`SubjectReference` names the meeting the check concerns.

## Read the reports in a scope you select

Call `ObservationOperations.Collect` with the reports relevant to your
question, on the thread that owns the data. The caller selects the observer,
subject, context and moment as needed before collecting. RimWeave reads the
supplied sequence and counts repeated references to the same instance once.
Distinct instances stay separate even if their identities or field values
match. The result contains read-only lists of the original report instances.

| Status | Meaning |
| --- | --- |
| `NotPresent` | The scope contains no reports. |
| `Found` | One distinct report has readable metadata. Its observation fields can still be unknown. |
| `Ambiguous` | Several distinct reports have readable metadata. The caller can inspect every report in `Matches`. |
| `InvalidMetadata` | At least one report has a metadata load error. Read `InvalidCandidates` for diagnostics and `Matches` for the reports with readable metadata. This status takes precedence over the match count. |

Omitted attribution and provenance are valid. A null sequence or a null entry
is rejected. The status describes the supplied reports. Your mod decides what
to display and owns sensing, storage, persistence and any gameplay response.

## Show two reports about the same meeting

The room monitor and dialogue log below supply reports captured for the same
pawn, meeting, room and tick. The room monitor saw a clear line of sight and
recorded non-perception. The dialogue log recorded a response and left line of
sight unknown. The journal prints both accounts with their sources and leaves
the disagreement visible.

```csharp
using System;
using RimWeave.Contributions;
using RimWeave.Observations;

const string witness = "pawn:Rowan";
const string meeting = "meeting:12";
const string room = "room:Study";
const long tick = 4600;

var roomMonitor = new Observation(
    DescribeSource("example.roommonitor", "sleep-check", "check:18"),
    observerReference: witness, subjectReference: meeting, contextReference: room,
    tick: tick, isPresent: true, hasLineOfSight: true, hasPerceived: false);

var dialogueLog = new Observation(
    DescribeSource("example.dialoguelog", "recorded-reply", "reply:42"),
    observerReference: witness, subjectReference: meeting, contextReference: room,
    tick: tick, hasPerceived: true);

// Two journal indexes returned the same room monitor instance.
var result = ObservationOperations.Collect(new[] { roomMonitor, dialogueLog, roomMonitor });

Console.WriteLine($"Witness reports: {result.Status}");
foreach (var report in result.Matches)
{
    Console.WriteLine(
        $"{report.Metadata.Identity?.OwnerId ?? "Unknown provider"} " +
        $"({report.Metadata.Origin?.SourceReference ?? "unknown source"}): " +
        $"present {DescribeFlag(report.IsPresent)}, " +
        $"line of sight {DescribeFlag(report.HasLineOfSight)}, " +
        $"perceived {DescribeFlag(report.HasPerceived)}");
}

foreach (var report in result.InvalidCandidates)
{
    Console.WriteLine($"Unreadable report metadata: {report.Metadata.LoadError}");
}

static ContributionMetadata DescribeSource(string provider, string method, string source)
{
    var metadata = new ContributionMetadata();
    metadata.AssignIdentity(new ContributionId(provider, "meeting-witness"));
    metadata.DescribeOrigin(new ContributionOrigin(new ContributionOriginType(provider, method), source));
    return metadata;
}

static string DescribeFlag(bool? value) => value switch
{
    true => "yes",
    false => "no",
    null => "unknown"
};
```

The result is `Ambiguous` with two matches. The room monitor's perception is
`no` and the dialogue log's perception is `yes`. The dialogue log's presence
and line of sight both display as `unknown`.
