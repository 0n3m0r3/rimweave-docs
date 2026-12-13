---
title: Describe extension activities
description: Share a provider-owned activity, its declared participants and roles, and the objects and place involved.
---

# Describe extension activities

A workshop mod runs a lesson where one colonist shows another how to repair a
tool at a workbench. A second mod wants to display the lesson on a participant's
panel. The workshop mod can share that context directly, including who is
teaching, what they are repairing and where the lesson takes place.

## Declare the context your mod owns

Implement `IActivityDescription<TParticipant, TItem, TSupport, TLocation>` on a
provider-owned object. Use [shared contribution metadata](../concepts/contributions.md)
to assign a `ContributionId` that identifies the description within the
collection cooperating mods query. Use an `ActivityKey` for the kind of
activity and an `ActivityRoleKey` for each participant's role. These vocabulary
keys have no registration step. They use an invariant lowercase namespace and
a case-sensitive local identifier. Both parts must be nonblank and have no
surrounding whitespace.

Supply one `ActivityParticipant<TParticipant>` for each declared participant
and role. One pawn can have several roles. Include a witness only when your mod
explicitly assigns that pawn a role. An activity may also have an empty
participant list, no used items, no supports or no declared location. Use empty
lists for missing entries and `null` for an unspecified location.

Keep all getters passive and query them on the owning domain's mutation thread.
Your mod manages the description's availability, storage and persistence.
Jobs, reservations and gameplay effects stay with the systems that own them.

## Read a description or look up a participant

- `ActivityDescriptionOperations.Read(source)` checks the exact source's
  metadata and availability before reading its activity data. It returns
  `InvalidMetadata` for a metadata load error, `MissingIdentity` for readable
  metadata with no identity, or `ProviderUnavailable` when an attributed
  provider cannot supply the description. Only `Available` includes a snapshot.
- `ActivityDescriptionOperations.Read(candidates, identity)` looks for the
  contribution in the caller's scope. Repeated references count once. Distinct
  matches yield `Ambiguous`, and unreadable metadata takes precedence as
  `InvalidMetadata`. Only `Found` produces a `Reading`. That reading can
  still report `ProviderUnavailable`.
- `ActivityDescriptionOperations.FindByParticipant(candidates, pawn)` finds
  available, attributed sources whose assignments include that exact instance.
  Inspect `Lookup.Matches` for the sources observed, even when several match
  or `Lookup.Status` is `InvalidMetadata`. Candidates with unreadable
  metadata, missing identity or unavailable data are reported in
  `Lookup.InvalidCandidates`, `MissingIdentityCandidates` and
  `UnavailableCandidates`, respectively. Check all three before interpreting
  an empty match list as absence within the scope.

Snapshots copy the lists in order of first occurrence. Participant assignments
are deduplicated by participant reference and role key value. Items and
supports are deduplicated independently by reference. The objects in a
snapshot remain live provider-owned references. `HasParticipant`, `UsesItem`,
`UsesSupport` and `IsAt` compare the exact instances. Provider exceptions
propagate to the caller.

## Show a repair lesson on a pawn's panel

The provider creates a description when its lesson begins and keeps it in its
own collection for the map. This example uses RimWorld's `Pawn` for
participants, `Thing` for the tool and workbench, and `Map` for the place.
The host calls `End` when the lesson stops supplying context and updates its
collection as part of its own lifecycle. The panel reads the provider's
collection on the game thread.

```csharp
#nullable enable
using System;
using System.Collections.Generic;
using RimWeave.Activities;
using RimWeave.Contributions;
using Verse;

public sealed class RepairLesson : IActivityDescription<Pawn, Thing, Thing, Map>
{
    private const string Vocabulary = "example.workshop";
    private static readonly ActivityRoleKey Instructor = new(Vocabulary, "Instructor");
    private static readonly ActivityRoleKey Apprentice = new(Vocabulary, "Apprentice");

    public ContributionMetadata Metadata { get; } = new();
    public bool IsAvailable { get; private set; } = true;
    public ActivityKey Activity { get; } = new(Vocabulary, "RepairLesson");
    public IReadOnlyList<ActivityParticipant<Pawn>> Participants { get; }
    public IReadOnlyList<Thing> UsedItems { get; }
    public IReadOnlyList<Thing> Supports { get; }
    public Map? Location { get; }

    public RepairLesson(string lessonId, Pawn instructor, Pawn apprentice,
        Thing tool, Thing workbench, Map map)
    {
        Metadata.AssignIdentity(new ContributionId(Vocabulary, lessonId));
        Participants = Array.AsReadOnly(new ActivityParticipant<Pawn>[]
        {
            new(instructor, Instructor),
            new(apprentice, Apprentice)
        });
        UsedItems = Array.AsReadOnly(new[] { tool });
        Supports = Array.AsReadOnly(new[] { workbench });
        Location = map;
    }

    public void End() => IsAvailable = false;
}

public static class WorkshopPanel
{
    public static IReadOnlyList<string> DescribeLessons(
        IEnumerable<RepairLesson> lessonsOnThisMap, Pawn selectedPawn)
    {
        var result = ActivityDescriptionOperations.FindByParticipant<
            Pawn, Thing, Thing, Map>(lessonsOnThisMap, selectedPawn);
        var lines = new List<string>();
        bool incomplete = result.Lookup.InvalidCandidates.Count > 0
            || result.MissingIdentityCandidates.Count > 0
            || result.UnavailableCandidates.Count > 0;

        foreach (var source in result.Lookup.Matches)
        {
            var lesson = ActivityDescriptionOperations.Read(source).Description;
            if (lesson is null || !lesson.HasParticipant(selectedPawn))
            {
                incomplete = true;
                continue;
            }

            foreach (var assignment in lesson.Participants)
            {
                if (ReferenceEquals(assignment.Participant, selectedPawn))
                    lines.Add($"{lesson.Activity.LocalId}: {assignment.Role.LocalId}");
            }
        }

        if (incomplete)
            lines.Add("Some activity information is unavailable.");
        else if (lines.Count == 0)
            lines.Add("No repair lesson in this workshop scope.");

        return lines.AsReadOnly();
    }
}
```

Give each lesson a distinct `lessonId` within the map's collection. With a
single available lesson, selecting the apprentice shows
`RepairLesson: Apprentice`. Selecting a nearby pawn with no assigned role
shows no lesson when the query is complete. If the provider ends the lesson
while its description is still in the collection, the panel reports incomplete
information. A panel that already knows a lesson's identity can call the
scoped `Read` overload to open details for that lesson.

## API reference coverage

This guide describes the activity contracts in the framework source. The
[generated API snapshot](../compatibility/versions.md) is pinned to an earlier
revision. The workshop example illustrates an extension-owned integration with
RimWorld objects.
