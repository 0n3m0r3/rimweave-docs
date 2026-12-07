---
title: Describe extension attachments
description: Share a provider-owned link between a subject and a support, and inspect its current state.
---

# Describe extension attachments

A field gear mod clips a pawn's safety harness to an anchor. An inspection panel
from another mod needs to show who declared the link and whether the anchor is
still available. The link can outlive the anchor's usefulness because the
provider may keep a reference to the destroyed object for its records.

The `RimWeave.Attachments` contracts let both mods refer to that link. The
provider owns the relationship, its storage and persistence, and any gameplay
rules. Reading a link grants no reservation, applies no restriction and changes
neither endpoint. Use [extension locks](extension-locks.md) when a provider
also offers its own release policy.

## Declare the link and its points

Implement `IAttachment<TSubject, TSupport>`, which extends
<xref:RimWeave.Contributions.IContribution>. Both endpoints are reference
types. For example, a support can be an anchor object or another pawn.
Keep the getters passive and report availability in `State`, even when you
retain a reference to an unavailable endpoint.

Each identifier answers a different question.

| Identifier | What it describes |
| --- | --- |
| <xref:RimWeave.Contributions.ContributionId> | Who declared this contribution and the name they assigned it. |
| `AttachmentKey` | What kind of link or occupation the provider declares. |
| `AttachmentPointKey` | An optional connection point on either endpoint. Supply each point independently. |

Both vocabulary key types normalize `NamespaceId` to invariant lowercase
and preserve the case of `LocalId`. Each part must be nonblank and have no
surrounding whitespace. Cooperating mods agree on the meaning of the keys.
RimWeave needs no registration or catalog lookup, and a point key supplies no
coordinates or native body-part mapping.

## Read one link or a collection you supply

Call the read operations on the thread that owns the provider's state.
`AttachmentOperations.Read(attachment)` reads one exact provider.
`AttachmentOperations.ReadScope(candidates, subject, support)` enumerates
your collection once. Omit an endpoint filter or pass `null` to leave it
unconstrained. Each supplied endpoint must match by reference. Repeated
references to the same provider count once. Distinct providers remain in
the results even when their contribution identities agree.

| Read status | What you can inspect |
| --- | --- |
| `Observed` | The declared identity, key, endpoint references, optional points and lifecycle state at the time of the read. |
| `MissingIdentity` | The source provider has readable metadata but no assigned identity. In a scoped read it appears only if it matches the supplied filters. |
| `InvalidMetadata` | The source provider has a metadata load error. A scoped read includes this outcome for each affected provider anywhere in the supplied collection, without inspecting its endpoints. Other providers can still be read. |

Every result retains the exact provider in `Source`. The description fields
are populated only for `Observed` results. A null metadata object, a null
key on a read description or an undefined lifecycle state is a provider
contract error. Exceptions from provider getters and candidate enumeration
propagate.

For an observed result, inspect `State`. `Active` means both endpoints
are available according to the provider. The provider can also report
`Detached`, `SubjectUnavailable`, `SupportUnavailable` or `Invalid`.
If the provider reports `Active` with a null endpoint, the read reports
`SubjectUnavailable` or `SupportUnavailable`. When both are null,
`SubjectUnavailable` takes precedence. An observed result is a snapshot.
Read again to get the current state.

## Show a harness link after its anchor is destroyed

The provider below uses a RimWorld `Pawn` as the subject and a `Thing`
as the anchor. The field gear mod creates the description after its own
gameplay code establishes the link, passing its own local name as `linkId`.
The panel receives the providers that the cooperating mods make available.

```csharp
#nullable enable
using System.Collections.Generic;
using RimWeave.Attachments;
using RimWeave.Contributions;
using Verse;

internal sealed class HarnessAttachment : IAttachment<Pawn, Thing>
{
    public HarnessAttachment(Pawn pawn, Thing anchor, string linkId)
    {
        Subject = pawn;
        Support = anchor;
        Metadata.AssignIdentity(new ContributionId("example.fieldgear", linkId));
    }

    public ContributionMetadata Metadata { get; } = new();
    public AttachmentKey Key { get; } = new("example.fieldgear", "SafetyHarness");
    public Pawn? Subject { get; }
    public Thing? Support { get; set; }
    public AttachmentPointKey? SubjectPoint { get; } =
        new("example.fieldgear", "HarnessRing");
    public AttachmentPointKey? SupportPoint => null;
    public bool Detached { get; set; }

    public AttachmentState State
    {
        get
        {
            if (Detached)
                return AttachmentState.Detached;
            if (Subject is not { Dead: false, Destroyed: false })
                return AttachmentState.SubjectUnavailable;
            if (Support is not { Destroyed: false })
                return AttachmentState.SupportUnavailable;

            return AttachmentState.Active;
        }
    }
}

internal static class HarnessPanel
{
    public static List<string> ReadRows(
        IEnumerable<IAttachment<Pawn, Thing>> providers, Pawn pawn)
    {
        var rows = new List<string>();
        foreach (var read in AttachmentOperations.ReadScope(providers, subject: pawn))
        {
            if (read.Status == AttachmentReadStatus.Observed)
                rows.Add($"{read.Identity?.OwnerId}/{read.Identity?.LocalId}: {read.State}");
            else
                rows.Add($"Attachment description unavailable: {read.Status}");
        }

        return rows;
    }
}
```

With both endpoints available, the panel shows `Active`. After the anchor
is destroyed, the same pawn-scoped read shows `SupportUnavailable` even
while `Support` retains the anchor. If the provider later clears that
reference, the pawn-scoped read still includes the link, and a read filtered
by the old anchor omits it. The owner can also inspect that exact link using
`AttachmentOperations.Read(attachment)` after either endpoint reference is
cleared.

The attachment contracts can be tested without game assemblies. This example
uses the native endpoint properties to illustrate one provider's policy.
Connect persistence and gameplay hooks in the owning mod.
