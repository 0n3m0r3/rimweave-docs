---
title: Scope temporary apparel presentation
description: Track temporary visual requests for worn items and clean up one activity when it ends or is interrupted.
---

# Scope temporary apparel presentation

A fitting activity hides a pawn's sash in a preview. Another activity requests
a folded graphic for the same sash, and a second mod requests its own visual
effect. When the fitting ends, the renderer needs to know which requests still
apply before it refreshes the preview.

## Describe one request

Create an immutable `ApparelPresentationRequest` from
`RimWeave.ApparelPresentation`. Give it a <xref:RimWeave.Contributions.ContributionId>
for provider attribution, then supply four identifiers:

| Identifier | What to supply |
| --- | --- |
| `ActivityId` | A distinct key for each live activity instance within the provider, across all wearers. |
| `WearerId` | A key for the wearer associated with the request. |
| `ApparelId` | A key for the specific garment instance. |
| `EffectId` | A key understood by your renderer, such as a hidden or folded appearance. |

These four keys are case-sensitive and kept verbatim. Each must be nonblank and
have no surrounding whitespace. As with other contribution identities,
`ContributionId` normalizes the owner to invariant lowercase.

Your mod keeps the active requests and decides how their effect keys map to
visuals. RimWeave creates no registry and installs no renderer or activity hooks.
Native wearing, coverage and protection remain governed by the game. See
[Read native apparel coverage](native-apparel.md).

## Clean up when an activity stops

Call `ApparelPresentationQueries.SelectForActivity` from your normal completion
and interruption handlers. Pass the active collection, provider owner and exact
activity key. The query enumerates the collection once and returns a read-only
snapshot in input order. It retains duplicates and overlapping effects without
choosing a winner. It selects by owner and activity alone, so cleanup still
works after the wearer or item becomes unavailable.

Remove the selected entries from your own collection, then reevaluate the
preview from the remaining requests and current equipment. Restoring an old
graphic directly could override a request from a still-active activity.

## Example: finish a fitting and interrupt a pose

The fitting and a photo pose both refer to the same garment. A peer mod uses
the same activity key as the fitting. Both callbacks use the same cleanup
function. The assertions show which requests the renderer should consider
after each callback.

```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using RimWeave.ApparelPresentation;
using RimWeave.Contributions;

const string fittingActivity = "fitting:42";
const string photoActivity = "photo:18";
const string wearer = "pawn:7";
const string sash = "apparel:91";

var outfitter = new ContributionId("example.outfitter", "sashPreview");
var tailor = new ContributionId("example.tailor", "sashPreview");

var fitting = new ApparelPresentationRequest(outfitter, fittingActivity, wearer, sash, "hide");
var photo = new ApparelPresentationRequest(outfitter, photoActivity, wearer, sash, "folded");
var peer = new ApparelPresentationRequest(tailor, fittingActivity, wearer, sash, "tucked");
var active = new List<ApparelPresentationRequest> { fitting, photo, peer };

// The fitting completes.
StopActivity(outfitter.OwnerId, fittingActivity);
Debug.Assert(active.SequenceEqual(new[] { photo, peer }));

// The photo pose is interrupted, even if the pawn or sash is gone.
StopActivity(outfitter.OwnerId, photoActivity);
Debug.Assert(active.SequenceEqual(new[] { peer }));

void StopActivity(string ownerId, string activityId)
{
    var stopped = ApparelPresentationQueries.SelectForActivity(active, ownerId, activityId);
    foreach (var request in stopped)
        active.Remove(request);
}
```

The standalone contract tests cover key validation, scoped selection, retained
duplicates and read-only snapshots. The example uses the framework source
contract ahead of the generated API snapshot and exercises collection cleanup.
Your mod supplies the renderer integration.
