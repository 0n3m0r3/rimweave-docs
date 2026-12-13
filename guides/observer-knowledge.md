---
title: Read what a pawn knows about an incident
description: Use attributed reports to show partial or conflicting information about the same incident to different pawns.
---

# Read what a pawn knows about an incident

A colony journal mod records that a supply crate was moved. Asha saw the
destination. Bo heard who moved it. Later, Asha hears a different destination
from another pawn. The journal needs to show what each pawn learned and leave
the disagreement visible.

The `RimWeave.Knowledge` contracts use [shared contribution identities and metadata](../concepts/contributions.md).
They run on data supplied by your mod. Your mod decides when a pawn learns
something, which reports to store or share, and how to display the result.

## Describe the incident and each report

- `KnowledgeFact` holds a `ContributionId` and the fields declared by the
  fact provider. A view uses the fact's ID alone, so fields declared on the
  fact never fill gaps in a pawn's reports.
- `KnowledgeObservation` holds a fact ID, a caller-defined observer ID,
  the fields the observer learned, and `ContributionMetadata`. Metadata can
  name the report's contributor and describe its origin. For example, a witness
  can be the source of a report that a different pawn received. A report with
  readable metadata can be used even if its identity or origin is undeclared.
- `KnowledgeView.Read(factId, observerId, observations)` reads the supplied
  collection once and selects reports for that exact pair. Fact IDs use the
  usual `ContributionId` equality, with a lowercase-normalized provider ID
  and a case-sensitive local ID. Observer IDs, field keys and field values
  are case-sensitive tokens.

Choose fact and observer IDs that distinguish them within the collection you
query. Observer IDs, field keys and field values must be nonblank and have no
surrounding whitespace. Fact and report fields are read-only snapshots, and
each key can occur only once in a field collection. An empty report can record
awareness of the incident. Check `Observations` to distinguish that case from
an empty set of usable reports.

## Interpret each field

| `KnowledgeFieldStatus` | What the supplied reports establish |
| --- | --- |
| `Unknown` | No scoped report supplies the field and the metadata is readable. |
| `Known` | At least one scoped report supplies the field, all supplied values agree, and the metadata is readable. |
| `Conflicting` | Scoped reports supply different values and the metadata is readable. |
| `InvalidMetadata` | At least one scoped report has a metadata load error. This takes precedence for every field. |

`Value` is available only for `Known`. `ReportedValues` lists the distinct
values from usable reports in ordinal order, including when metadata errors
make the evidence incomplete. Missing fields on individual reports do not count
as different values. `Observations` retains usable reports in input order,
including separate instances that agree. Repeated references to the same report
instance count once.

Reports with unreadable metadata are excluded from `Observations`. Their load
errors are available in `MetadataErrors`. An error on a report about a different
fact or observer leaves the current view unaffected. Read on the owning domain's
mutation thread if its collection or metadata can change. A view retains the
original metadata objects, and a new view reads the current collection.

## Show two pawns' accounts of the same incident

The journal keeps the incident and its reports in mod-owned storage. This
example uses an array as that storage and renders field readings for Asha and
Bo. The report factory records who supplied each account separately from the
pawn who learned it.

```csharp
using System;
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.Knowledge;

const string journal = "example.colonyjournal";
var incident = new KnowledgeFact(
    new ContributionId(journal, "crate-moved-42"),
    new Dictionary<string, string>
    {
        ["crate"] = "medical-supplies",
        ["destination"] = "hospital",
        ["moved-by"] = "pawn-cora"
    });

KnowledgeObservation[] reports =
[
    Report("pawn-asha", "report-1", "witnessed", "pawn-asha", "destination", "hospital"),
    Report("pawn-asha", "report-2", "relayed", "pawn-dara", "destination", "warehouse"),
    Report("pawn-bo", "report-3", "relayed", "pawn-cora", "moved-by", "pawn-cora")
];

var asha = KnowledgeView.Read(incident.Id, "pawn-asha", reports);
var bo = KnowledgeView.Read(incident.Id, "pawn-bo", reports);

Console.WriteLine(Describe(asha.ReadField("destination"))); // Conflicting reports (hospital, warehouse)
Console.WriteLine(Describe(bo.ReadField("destination")));   // Unknown
Console.WriteLine(Describe(bo.ReadField("moved-by")));      // pawn-cora

foreach (var report in asha.Observations)
    Console.WriteLine(report.Metadata.Origin?.SourceReference); // pawn-asha, then pawn-dara

KnowledgeObservation Report(
    string observerId, string reportId, string originKind, string sourceId,
    string fieldKey, string fieldValue)
{
    var metadata = new ContributionMetadata();
    metadata.AssignIdentity(new ContributionId(journal, reportId));
    metadata.DescribeOrigin(
        new ContributionOrigin(new ContributionOriginType(journal, originKind), sourceId));

    return new KnowledgeObservation(
        incident.Id, observerId, metadata,
        new Dictionary<string, string> { [fieldKey] = fieldValue });
}

static string Describe(KnowledgeFieldReading reading) => reading.Status switch
{
    KnowledgeFieldStatus.Known => reading.Value!,
    KnowledgeFieldStatus.Conflicting =>
        $"Conflicting reports ({string.Join(", ", reading.ReportedValues)})",
    KnowledgeFieldStatus.InvalidMetadata => "Report data unavailable",
    _ => "Unknown"
};
```

The fact declares the hospital as the destination, while Asha's view retains
both reported destinations and Bo's view leaves the destination unknown.
The agreement status describes the supplied evidence. Your mod owns any
verification, access controls, save/load behavior and integration with RimWorld
events.

## Verified boundary

The standalone contract tests cover observer and fact scoping, reports with
no fields, conflicting values, source attribution, and metadata load errors.
This guide covers a [newer framework preview](../compatibility/versions.md#contracts-added-after-the-api-snapshot)
than the generated API snapshot. The example uses the standalone contracts
without native pawn, event or save integration.
