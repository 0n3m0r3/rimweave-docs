---
title: Evaluate visual variants and fallbacks
description: Check which declared visual variants can be used when a resource pack is incomplete or withdrawn.
---

# Evaluate visual variants and fallbacks

A mod draws a winter coat overlay using a texture and a mask from an optional
art pack. If the mask is missing, the mod can use a plain coat overlay from
another pack that explicitly supports the winter request. The renderer needs
to know which choices are usable and which resource keys are missing.

The `RimWeave.PresentationFallbacks` contracts evaluate the declarations and
resource keys your mod supplies. Providers agree on the keys. Your mod checks
which resources are available, chooses what to draw and applies that choice.
This contract is described here ahead of its inclusion in the generated API
reference.

## Declare what each variant needs

A `PresentationCandidate` holds a provider's
<xref:RimWeave.Contributions.ContributionId>, its exact variant key, every
required resource key and any request keys listed in `FallbackFor`.
For example, the plain coat can declare `winter` in `FallbackFor` and
`plain` as its own exact variant. Each fallback applies directly to the
named request. For a third variant to serve a winter request, it must also
explicitly name `winter`.
The constructor rejects a `FallbackFor` list that includes the candidate's
own `Variant` key.

Pass declarations for one rendering decision, such as a single coat overlay,
and build a `PresentationAvailability` snapshot from the resources your
renderer can currently use. Evaluation checks membership in that snapshot.
An empty availability snapshot means no keys are available. An empty
`RequiredResources` list means a candidate has no resource requirements.
Variant, fallback and resource keys use case-sensitive ordinal comparison
and must be nonblank with no surrounding whitespace.

## Read the best tier and the diagnostics

Call `PresentationFallbackEvaluator.Evaluate` with the request key, current
candidates and availability snapshot. `Candidates` includes the declared
match and missing keys for every evaluated candidate. A candidate is usable
when it matches the request and all of its required keys are available.

| `BestMatch` | `BestMatches` |
| --- | --- |
| `Exact` | Every usable candidate with the requested variant key. |
| `DeclaredFallback` | Every usable candidate that names the request in `FallbackFor`, when no exact candidate is usable. |
| `None` | An empty list. |

`IsAmbiguous` means several candidates share the best usable tier. The list
order is for diagnostics. If you need a single candidate, use an explicit
caller policy for ties.

- `DuplicateIdentities` covers the entire supplied scope, including unusable
  candidates. Repeated references to the same candidate count once. Distinct
  instances count separately even if their declarations are identical.
- A provider can call `candidate.Metadata.ClaimExclusiveResponsibility` to
  claim a named job. `ConflictingExclusiveResponsibilities` reports keys
  claimed by multiple usable candidates, including an exact match and a
  lower-tier fallback. The claim keys are case-sensitive.

These diagnostics leave the ranking intact. Your mod can decide how to
respond to a conflict even when there is a single best match.

## Reevaluate a coat overlay as art packs change

In this example, a renderer keeps its base coat whenever it has no unique,
conflict-free overlay. Each call represents a fresh pass using the current
resource inventory and the declarations still in scope. The console output
stands in for applying the overlay identified by the selected contribution.

```csharp
using System;
using System.Collections.Generic;
using RimWeave.Contributions;
using RimWeave.PresentationFallbacks;

var winter = new PresentationCandidate(
    new ContributionId("example.winterart", "coat-overlay"),
    "winter", ["winter-coat-texture", "winter-coat-mask"]);
var plain = new PresentationCandidate(
    new ContributionId("example.coatart", "coat-overlay"),
    "plain", ["plain-coat-texture"], fallbackFor: ["winter"]);

var candidates = new List<PresentationCandidate> { winter, plain };
var availableKeys = new HashSet<string>(StringComparer.Ordinal)
{
    "winter-coat-texture",
    "plain-coat-texture"
};

ShowOverlay(candidates, availableKeys); // DeclaredFallback: example.coatart

availableKeys.Add("winter-coat-mask");
ShowOverlay(candidates, availableKeys); // Exact: example.winterart

// The winter provider withdraws its declaration while its art is still cached.
candidates.Remove(winter);
ShowOverlay(candidates, availableKeys); // DeclaredFallback: example.coatart

availableKeys.Remove("plain-coat-texture");
ShowOverlay(candidates, availableKeys); // Keep the base coat.

static void ShowOverlay(IEnumerable<PresentationCandidate> candidates,
    IEnumerable<string> availableKeys)
{
    var result = PresentationFallbackEvaluator.Evaluate(
        "winter", candidates, new PresentationAvailability(availableKeys));

    foreach (var candidate in result.Candidates)
    {
        if (candidate.DeclaredMatch != PresentationMatch.None
            && candidate.MissingResources.Count > 0)
        {
            Console.WriteLine($"{candidate.Identity.OwnerId} is missing "
                + string.Join(", ", candidate.MissingResources));
        }
    }

    if (result.BestMatches.Count != 1
        || result.DuplicateIdentities.Count > 0
        || result.ConflictingExclusiveResponsibilities.Count > 0)
    {
        Console.WriteLine("Keep the base coat.");
        return;
    }

    var overlay = result.BestMatches[0];
    Console.WriteLine($"{result.BestMatch}: {overlay.Identity.OwnerId}");
}
```

Keep the declarations and their metadata stable during a call. When resources
or providers change, evaluate again with the updated inputs. An earlier
result remains a snapshot of what was observed during that call.
