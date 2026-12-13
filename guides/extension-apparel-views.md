---
title: Declare extension apparel views
description: Share attributed visibility, coverage and protection claims for one garment in a display context.
---

# Declare extension apparel views

A clinic's equipment panel hides a reinforced glove in its hand illustration
while still showing that the glove covers and protects the hand. A second mod
may ask the panel to show the same glove. RimWeave lets the panel read both
declarations, see where they disagree and identify who supplied them.

Use the [native apparel tracker](native-apparel.md) to find what the pawn is
wearing. An apparel view describes what cooperating mods declare for their
display. Reading it leaves equipment and rendering untouched and performs no
native armor calculation.

## Agree on a garment and display zone

An `ApparelViewScope<TApparel, TTarget>` names one garment instance, one target
instance, a display context and a zone within it. In RimWorld, the target can be
the pawn wearing the garment. Both objects match by reference. Two gloves of the
same definition remain separate, even when worn on the same pawn.

Providers and consumers agree on context and zone keys such as
`medical-display` and `left-hand`. The keys must be nonblank and have no
surrounding whitespace. They match exactly using case-sensitive ordinal
comparison. RimWeave applies no wildcard or automatic mapping to body parts or
native coverage groups.

## Read each dimension independently

An `ApparelViewContribution<TApparel, TTarget>` associates a scope with
a [contribution identity](../concepts/contributions.md) and three optional
values. Set `visible`, `covers` and `protects` independently. Use `false` for
an explicit negative and omit a value or pass `null` when the provider has no
claim on that dimension.

Call `ApparelViewOperations.Read(candidates, scope)` with the declarations your
integration collects. The operation reads the sequence once and returns a
status for each of `Visibility`, `Coverage` and `Protection`.

| Status | Meaning in the requested scope |
| --- | --- |
| `Unspecified` | No matching contribution gives an explicit value. |
| `No` | At least one gives `false` and none give `true`. |
| `Yes` | At least one gives `true` and none give `false`. |
| `Conflict` | Matching contributions give both `true` and `false`. |

A disagreement affects only its own dimension. The panel owns its handling of
`Unspecified` and `Conflict`, such as leaving the image to its existing display
policy and listing the providers in a diagnostic. The result's read-only
`Contributions` list retains matching declaration instances in encounter order,
including declarations with all values omitted. Repeated references count once.
Distinct declarations can share a source identity and each still counts.

## Read the view of a worn glove

On the simulation thread, pass the initialized pawn and the exact glove instance
selected by the panel. This example takes the clinic mod's optional visibility
claim as an input and writes statuses the panel can display.

```csharp
using System;
using System.Linq;
using RimWeave.ApparelViews;
using RimWeave.Contributions;
using RimWorld;
using Verse;

public static class HandEquipmentPanel
{
    public static void WriteGloveView(
        Pawn pawn, Apparel glove, bool? clinicVisibility, Action<string> writeLine)
    {
        if (!pawn.apparel.WornApparel.Any(item => ReferenceEquals(item, glove)))
        {
            writeLine("The selected glove is no longer worn.");
            return;
        }

        var scope = new ApparelViewScope<Apparel, Pawn>(glove, pawn, "medical-display", "left-hand");
        var gearView = new ApparelViewContribution<Apparel, Pawn>(
            new ContributionId("example.fieldgear", "reinforced-glove"),
            scope,
            visible: false,
            covers: true,
            protects: true);
        var clinicView = new ApparelViewContribution<Apparel, Pawn>(
            new ContributionId("example.clinic", "hand-illustration"),
            scope,
            visible: clinicVisibility);

        var view = ApparelViewOperations.Read(new[] { gearView, clinicView }, scope);
        writeLine($"Visibility: {view.Visibility}, coverage: {view.Coverage}, protection: {view.Protection}");

        if (view.Visibility == ApparelViewStatus.Conflict)
        {
            foreach (var claim in view.Contributions.Where(claim => claim.Visible.HasValue))
            {
                var identity = claim.Metadata.Identity!;
                writeLine($"{identity.OwnerId}/{identity.LocalId} declares visibility {claim.Visible}");
            }
        }
    }
}
```

With `clinicVisibility` set to `null`, the result is `No` for visibility and
`Yes` for both coverage and protection. With `true`, only visibility changes to
`Conflict` and the panel lists both providers' claims. The native tracker still
reports the glove as worn. The protection status records the gear mod's claim
for this display context.

Extensions own how declarations are collected and refreshed. The read result
captures membership and statuses at one point in time. Read again after an
equipment or provider change.
