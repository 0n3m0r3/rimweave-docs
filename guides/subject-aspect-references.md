---
title: Look up subject aspect references
description: Read attributed references to identity, anatomy and roles in an exact subject scope.
---

# Look up subject aspect references

A colony roster shows a character's profile, anatomy notes and role on each
survey trip. A profile mod may know the character even when an anatomy provider
has no record. The same character can guide one trip and observe another.
The roster can ask about each piece of information independently.

## Bind each reference to an exact scope

The types in `RimWeave.Identity` work with any reference-type subject. Create
a `SubjectAspectScope<TSubject>` with the subject instance and the aspect
(`Identity`, `Anatomy` or `Role`). For a role, also pass the exact activity or
other context object shared by providers and consumers. Identity and anatomy
scopes take a null context. Subject and context matching use object identity, so
two separate activity objects with equal values still describe different scopes.

A `SubjectAspectReference<TSubject>` carries that scope, the provider's
<xref:RimWeave.Contributions.ContributionMetadata>, the reported availability
and, when available, an opaque reference key. The metadata identifies the
contribution or records a load error and can also describe its origin. See
[contributions](../concepts/contributions.md) and [origins](../concepts/origins.md).
The provider owns the underlying data and defines the key's meaning and lifetime.
Treat the key as an exact string and ask the provider whether it can still be
used before accessing the data. A reference grants no permissions and assigns
no gameplay roles.

| Provider availability | What the provider reports |
| --- | --- |
| `Available` | It supplied a nonblank key with no surrounding whitespace. |
| `Unknown` | It does not know whether it has a reference. |
| `Absent` | It confirms there is no reference in this scope. |
| `Unsupported` | It does not support this scope. |
| `Unavailable` | It could not supply a reference at the time of collection. |

Use a null key for all states other than `Available`.

## Interpret the lookup before reading availability

Pass your integration's candidate collection to `SubjectAspectLookup.Resolve`
on the thread that owns the subject and collection. RimWeave filters by scope
before inspecting attribution, and the result holds references to the original
candidates. Lookups read the supplied collection and its metadata. Provider
discovery, storage, key resolution and any rules for choosing a provider belong
to the integration.

| Lookup status | What the lookup found |
| --- | --- |
| `NotPresent` | No reference was supplied for the requested scope. |
| `Found` | Exactly one reference with readable attribution. Check its `Availability` before using its key. A provider can explicitly report `Absent` here. |
| `Ambiguous` | Multiple distinct references have readable attribution in the scope. Inspect `Matches` for their providers and reported states. |
| `InvalidMetadata` | At least one in-scope reference has a metadata load error. Inspect `InvalidCandidates` alongside any valid `Matches`. |

Repeating an instance counts once. Distinct instances remain separate even when
their provider and key agree, or when one provider reports an unavailable key.
Invalid metadata takes precedence over the match count. The lookup never
infers another aspect from a match or selects a provider by collection order.

## Show one character on two survey trips

This roster example takes a RimWorld character (`Verse.Pawn`). The role scopes
share the trip objects that the roster will use for its queries. The sample
builds the records that cooperating providers would normally supply and formats
the results for inspection.

```csharp
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.Identity;
using Verse;

public static class SurveyRoster
{
    public static string[] Inspect(Pawn pawn)
    {
        var marshSurvey = new object();
        var ridgeSurvey = new object();
        var identity = new SubjectAspectScope<Pawn>(pawn, SubjectAspect.Identity);
        var anatomy = new SubjectAspectScope<Pawn>(pawn, SubjectAspect.Anatomy);
        var marshRole = new SubjectAspectScope<Pawn>(pawn, SubjectAspect.Role, marshSurvey);
        var ridgeRole = new SubjectAspectScope<Pawn>(pawn, SubjectAspect.Role, ridgeSurvey);

        var references = new[]
        {
            new SubjectAspectReference<Pawn>(identity,
                Attribute("example.colonyprofiles", "profile"),
                SubjectAspectAvailability.Available, "Profiles/42"),
            new SubjectAspectReference<Pawn>(anatomy,
                Attribute("example.anatomynotes", "anatomy-record"),
                SubjectAspectAvailability.Absent),
            new SubjectAspectReference<Pawn>(marshRole,
                Attribute("example.surveytrips", "marsh-role"),
                SubjectAspectAvailability.Available, "Roles/Guide"),
            new SubjectAspectReference<Pawn>(ridgeRole,
                Attribute("example.surveytrips", "ridge-role"),
                SubjectAspectAvailability.Available, "Roles/Observer")
        };

        return new[]
        {
            $"Profile: {Describe(references, identity)}",
            $"Anatomy: {Describe(references, anatomy)}",
            $"Marsh survey: {Describe(references, marshRole)}",
            $"Ridge survey: {Describe(references, ridgeRole)}"
        };
    }

    private static ContributionMetadata Attribute(string ownerId, string localId)
    {
        var metadata = new ContributionMetadata();
        metadata.AssignIdentity(new ContributionId(ownerId, localId));
        return metadata;
    }

    private static string Describe(
        IEnumerable<SubjectAspectReference<Pawn>> references,
        SubjectAspectScope<Pawn> scope)
    {
        var result = SubjectAspectLookup.Resolve(references, scope);
        switch (result.Status)
        {
            case ContributionLookupStatus.NotPresent:
                return "No provider reference";
            case ContributionLookupStatus.Ambiguous:
                return $"{result.Matches.Count} references require review";
            case ContributionLookupStatus.InvalidMetadata:
                return $"{result.InvalidCandidates.Count} references have unreadable attribution";
            case ContributionLookupStatus.Found:
                var match = result.Matches[0];
                var provider = match.Metadata.Identity!.OwnerId;
                return match.Availability == SubjectAspectAvailability.Available
                    ? $"{provider} ({match.ReferenceKey})"
                    : $"{provider} ({match.Availability})";
            default:
                return result.Status.ToString();
        }
    }
}
```

The profile displays `Profiles/42` and the anatomy provider reports `Absent`.
The marsh and ridge queries return `Roles/Guide` and `Roles/Observer`,
respectively. Removing the anatomy candidate changes its line to
“No provider reference”. Adding a second distinct reference to the marsh role
scope makes just that lookup ambiguous.

## Verification scope

Nineteen standalone contract tests exercise scope matching, reported availability,
duplicate references, competing providers and unreadable attribution without
loading the game. The roster example was checked against these contracts with a
stand-in for `Pawn`. Provider adapters and their in-game behavior require their
own integration tests.
