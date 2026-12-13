---
title: Declare presentation variants
description: Describe the roles and placement resources a visual pack needs for an activity.
---

# Declare presentation variants

A workshop mod defines an activity in which two pawns hoist a crate. One
visual pack depicts the work at a loading platform with a visible hook. A
second pack depicts the same work with a simpler setup. A renderer needs to
know which pack declared each variant and what it needs at the current site.
The workshop mod still decides how the activity runs.

## Give each variant a provider identity

A `PresentationDescriptor` in `RimWeave.Presentation` implements
<xref:RimWeave.Contributions.IContribution>. Its constructor assigns a
<xref:RimWeave.Contributions.ContributionId> to `Metadata.Identity`. The
identity names the provider and its local variant. Construction leaves the
exclusive responsibility unclaimed, so several packs can describe the same
activity.

`ActivityId` and `PackId` identify the activity and pack using names agreed on
by the cooperating mods. These names and each `PresentationRequirement.Id`
are case-sensitive and kept verbatim. Each must contain a nonblank value with
no surrounding whitespace.

Declare a separate `PresentationRequirement` for each participant role,
placement anchor, support or accessory. Use `IsRequired` for entries the
variant needs to be presented. An optional entry can be left out when its
resource is unavailable. The consumer interprets the identifiers and checks
availability for its current context.

Each list is copied into a read-only snapshot. An omitted or null list is
empty. Within a list, identifiers are compared using ordinal, case-sensitive
equality. Equal declarations collapse to the first occurrence and retain input
order. A null entry or two declarations for the same identifier with different
`IsRequired` values raise an argument exception. The same identifier can be
used independently in different lists.

## Look up a declared variant before checking the site

The two packs below provide descriptors to a renderer, which supplies a
scope for the hoisting activity. The renderer looks up the detailed variant
by provider and local identity. Its current scene supplies role bindings,
anchors, supports and accessories as sets of available identifiers.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using RimWeave.Contributions;
using RimWeave.Presentation;

const string activityId = "example.workshop/HoistCrate";
var detailedId = new ContributionId("example.workshopvisuals", "CrateLift");

var detailed = new PresentationDescriptor(
    detailedId, activityId, "example.workshopvisuals/LoadingYard",
    roles: new PresentationRequirement[]
    {
        new("Operator", isRequired: true),
        new("Handler", isRequired: true)
    },
    anchors: new[] { new PresentationRequirement("Hoist/LoadHook", isRequired: true) },
    supports: new[] { new PresentationRequirement("LoadingPlatform", isRequired: true) },
    accessories: new[] { new PresentationRequirement("SignalFlag", isRequired: false) });

var simple = new PresentationDescriptor(
    new ContributionId("example.simplevisuals", "CrateLift"),
    activityId, "example.simplevisuals/Workshop",
    roles: detailed.Roles);

var scope = new[] { detailed, simple };
var lookup = ContributionResolver.Resolve(scope, detailedId);
if (lookup.Status != ContributionLookupStatus.Found)
{
    Console.WriteLine($"Variant lookup: {lookup.Status}");
    return;
}

var variant = lookup.Matches.Single();
var roles = new HashSet<string>(StringComparer.Ordinal) { "Operator", "Handler" };
var anchors = new HashSet<string>(StringComparer.Ordinal);
var supports = new HashSet<string>(StringComparer.Ordinal) { "LoadingPlatform" };
var accessories = new HashSet<string>(StringComparer.Ordinal);

var missing = MissingRequired(variant.Roles, roles, "role")
    .Concat(MissingRequired(variant.Anchors, anchors, "anchor"))
    .Concat(MissingRequired(variant.Supports, supports, "support"))
    .Concat(MissingRequired(variant.Accessories, accessories, "accessory"))
    .ToArray();

Console.WriteLine(missing.Length == 0
    ? "Required scene resources are available."
    : $"Missing required resources: {string.Join(", ", missing)}");

static IEnumerable<string> MissingRequired(
    IEnumerable<PresentationRequirement> requirements, HashSet<string> available, string category)
{
    return requirements
        .Where(requirement => requirement.IsRequired && !available.Contains(requirement.Id))
        .Select(requirement => $"{category} {requirement.Id}");
}
```

The lookup returns `Found` and the example prints
`Missing required resources: anchor Hoist/LoadHook`. The absent flag is
optional. Adding the hook to the available anchors satisfies the resource
check shown here. If the detailed pack supplies no descriptor in this scope,
looking up its identity returns `NotPresent`. Two distinct descriptors with
that same identity yield `Ambiguous`. The simple pack has its own identity, even
though it uses the same local name.

Use the [shared contribution lookup rules](../concepts/contributions.md) for
attribution and scope. Construction validates declaration data only. Pack
discovery, resource binding, compatibility checks, fallback and rendering
belong to the cooperating mods. The activity can proceed under the workshop
mod's rules regardless of the renderer's choice.

## Verified boundary

The standalone contract tests cover provider attribution, case-sensitive
identifiers, requirement validation, read-only snapshots, missing resources
and scoped lookup. The example uses in-memory sets to represent a renderer's
scene. Use a framework revision that includes `RimWeave.Presentation` to try
it. The [generated API snapshot](../compatibility/versions.md) predates this
contract.
