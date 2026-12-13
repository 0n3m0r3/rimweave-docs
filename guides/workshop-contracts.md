---
title: Check equipment, materials and participants
description: Read what a workshop mod reports about a tool, a supply, a mentoring relationship and a participant's current decision.
---

# Check equipment, materials and participants

A workshop panel shows a repair lesson. The apprentice has gloves, the bench
has a roll of cloth and another colonist has offered to teach. Four providers
can answer four different questions about the lesson. A panel can show their
answers without starting a job, consuming cloth or deciding who may take part.

## Can the apprentice use the tool?

An equipment mod implements `IEquipmentActionContribution<TTarget>` in
`RimWeave.Equipment`. Call `EquipmentOperations.Read(gloves, apprentice, fineWork)`
with the exact target and the agreed `EquipmentActionKey`. The provider can
report `CapabilityProvided`, `ActionRestricted` or `Neutral`. If the gloves have
moved to another pawn, a reading for the original pawn can return
`TargetMismatch`. An unavailable provider leaves the question open.

When several pieces of equipment describe fine work, pass the collection and
inspect each entry in `Readings`. Keep the source identity with each answer.
The caller decides how to handle competing reports and the game's own checks.

## Is there enough cloth?

A supply mod implements `IMaterialDescription<TSource>` and keeps the quantity
in its own storage. `MaterialOperations.Read(description, roll, cloth)` checks
the declared material and the source. An available reading carries a quantity
and provenance. Provenance can be unknown, known or drawn from several sources.
Distinguish a missing roll from an available roll with zero metres left.

This example compares the reported amount with the recipe requirement. Run it
in a .NET 10 console project referencing the framework.

```csharp
using System;
using RimWeave.Materials;
using RimWeave.Properties;

var cloth = new MaterialKey("example.workshop", "Cloth");
var metres = new MeasurementScale("example.workshop", "Metres");
var rolls = new MeasurementScale("example.workshop", "Rolls");
var available = new MaterialQuantity(cloth, metres, 3);
var required = new MaterialQuantity(cloth, metres, 2);

Console.WriteLine(MaterialOperations.Compare(available, required));
Console.WriteLine(MaterialOperations.Compare(
    available, new MaterialQuantity(cloth, rolls, 1)));
```

The first comparison returns `GreaterThan`. The second returns
`IncompatibleScale` because the scales differ. The framework performs no
unit conversion. A different material key gives `IncompatibleMaterial`.
Reading or comparing quantities leaves the supply untouched.

## Who is teaching whom?

The mentoring mod supplies an `IDirectedRelation<TParticipant, TMotivation>`
in `RimWeave.Relations`. Call
`RelationOperations.Read(link, mentor, apprentice, teaching)` with a
`RelationKey`. Only an `Active` result supplies a value with the endpoint roles,
identity and optional motivation. Reversing two distinct, available participants
on this same link yields `ParticipantMismatch`. Read a separate link to check
the reverse direction. A mentoring link grants no access rights.

## Does the decision still apply?

Ask an `IWillingnessContribution<TParticipant>` in `RimWeave.Willingness`
about the expected `WillingnessContext<TParticipant>` using
`WillingnessOperations.Read(provider, context)`. The context compares the
subject, participant membership, activity, role and condition token. Reordering
the same participants has no effect. Replacing the mentor changes the context.

A `StaleContext` result retains the earlier decision for inspection. Request a
fresh decision before relying on it. For a `Current` result, inspect the stance,
boundaries and withdrawal separately. A participant who accepted earlier may
have requested withdrawal. The provider owns that state and the caller handles
the request. A [preference](extension-preferences.md) or an active mentoring
link cannot supply a missing decision.

## Query several providers

Pass only the [contributions](../concepts/contributions.md) relevant to the
lesson. Repeating the same object counts once. If metadata is unreadable,
handle `InvalidMetadata` before using any matches. For material and relation
lookups, an ambiguous match leaves `Reading` empty. Narrow the scope or use a
known contribution identity. Equipment and willingness queries can return
separate readings from several providers.

To show the lesson's participants, roles and workbench together, see
[Describe extension activities](extension-activities.md).
