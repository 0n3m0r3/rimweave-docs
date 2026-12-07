---
title: Evaluate candidates with extension providers
description: Consult attributed providers about a candidate for a role and interpret their independent readings in your mod.
---

# Evaluate candidates with extension providers

A caravan planner asks whether an animal can carry supplies on a route.
One mod reports spare carrying capacity. Another raises a veto because the
route is icy and the animal lacks suitable footing. The planner can show both
readings with their sources and decide whether to recommend the animal.

This guide covers the candidate evaluation preview and requires a framework
build that includes `RimWeave.Evaluation`. The generated API reference follows
the [exported framework revision](../compatibility/versions.md).

## Agree on a role and a context

Implement `ICandidateEvaluator<TCandidate, TContext, TScore>` to expose a
candidate binding, a role, a context key and the
[provider's contribution metadata](../concepts/contributions.md). Assign the
provider's contribution identity before making the evaluator available to
callers.

- Use an `EvaluationRoleKey` for what the candidate would do, such as
  `PackAnimal`, and an `EvaluationContextKey` for the kind of input the
  provider expects, such as `CaravanRoute`.
- Both keys compare by value within their own type. Each pairs a namespace
  normalized to invariant lowercase with a case-sensitive local name.
  Supply nonblank identifiers without surrounding whitespace. Cooperating
  mods agree on the keys directly.
- Bind the evaluator to the same candidate object the caller will pass.
  Separate objects with equal values have different bindings. A null
  binding means the provider's candidate is unavailable.
- Agree on the context data and score semantics. The caller passes the
  context data through to the evaluator. In the example below, an integer
  score represents spare carrying capacity in kilograms.

Keep metadata access, binding inspection and evaluation passive. Read
existing state and return a reading without changing the candidate, provider
state or simulation randomness. The caller supplies the evaluator or scope
and owns any later gameplay decision.

## Consult one provider or a caller-supplied scope

Call `CandidateEvaluationOperations.Evaluate` with the candidate, the role
key, the context key and the context data.

| First argument | What the operation reports |
| --- | --- |
| One evaluator | An outcome for that exact instance. A role, context or candidate mismatch returns `RoleMismatch`, `ContextMismatch` or `CandidateMismatch` without invoking the provider. |
| A sequence of evaluators | A read-only list of separate outcomes. The sequence is enumerated once, repeated references count once and providers with nonmatching keys or a binding to another candidate are skipped when their metadata is readable. Distinct instances can contribute even when their identities coincide. An empty scope yields an empty list. |

`InvalidMetadata` means the metadata carries a load error. In a scoped
evaluation it is reported even when there is no way to establish applicability,
and other providers can still contribute. A matching evaluator with readable
metadata but no assigned identity returns `MissingIdentity`. An attributed
evaluator with matching keys and a null candidate binding returns
`Unavailable`. These outcomes have a null `Reading`. Provider exceptions
propagate to the caller.

## Interpret each reading

Each result identifies the requested candidate, role and context, the exact
evaluator and its observed attribution. When the evaluator runs, its reading
can include a reason.

- `Evaluated` carries a verdict of `Approved`, `Rejected`, `Vetoed` or
  `Scored`. Use `TryGetScore` to retrieve a score. A successful read can
  return zero if the provider supplied zero.
- `Abstained`, `Unavailable` and `Invalid` can be reported by the provider
  without a verdict. For `Unavailable`, a populated `Reading` indicates
  that the provider ran and reported unavailability.

Results carry no priority. The calling mod decides how to handle
disagreement, missing data and scores according to its own policy.

## Review a pack animal for one route

The planner uses read-only records from its own model. Two cooperating
providers share the same role, context and candidate reference. The planner
asks both providers, shows each attributed reading and recommends the
animal only if every provider evaluated it, none rejected or vetoed it,
and at least one reported enough spare capacity.

```csharp
using System;
using System.Linq;
using RimWeave.Contributions;
using RimWeave.Evaluation;

var animal = new CaravanAnimal(40, HasIceGrip: false);
var route = new CaravanRoute(25, IsIcy: true);

var capacity = new RouteEvaluator("example.loads", animal, (candidate, trip) =>
    CandidateEvaluationReading<int>.Scored(
        candidate.CarryCapacityKg - trip.AssignedLoadKg, "Spare carrying capacity"));
var footing = new RouteEvaluator("example.footing", animal, (candidate, trip) =>
    trip.IsIcy && !candidate.HasIceGrip
        ? CandidateEvaluationReading<int>.Vetoed("The route requires ice grip")
        : CandidateEvaluationReading<int>.Approved("Footing is suitable"));

ICandidateEvaluator<CaravanAnimal, CaravanRoute, int>[] scope = [capacity, footing];
var results = CandidateEvaluationOperations.Evaluate(
    scope, animal, RouteEvaluator.PackRole, RouteEvaluator.RouteContext, route);

foreach (var result in results)
{
    var reading = result.Reading;
    string outcome = reading?.Verdict?.ToString() ?? result.Status.ToString();
    if (reading is not null && reading.TryGetScore(out int score))
        outcome = $"{outcome} ({score} kg)";

    Console.WriteLine($"{result.Identity?.OwnerId}: {outcome}. {reading?.Reason}");
}

bool recommend = results.All(result =>
        result.Status == CandidateEvaluationStatus.Evaluated &&
        result.Reading?.Verdict is not (CandidateEvaluationVerdict.Rejected or CandidateEvaluationVerdict.Vetoed))
    && results.Any(result => result.Reading is { } reading &&
        reading.TryGetScore(out int score) && score >= 10);
Console.WriteLine($"Recommend animal: {recommend}");

sealed record CaravanAnimal(int CarryCapacityKg, bool HasIceGrip);
sealed record CaravanRoute(int AssignedLoadKg, bool IsIcy);

sealed class RouteEvaluator : ICandidateEvaluator<CaravanAnimal, CaravanRoute, int>
{
    public static readonly EvaluationRoleKey PackRole = new("example.caravans", "PackAnimal");
    public static readonly EvaluationContextKey RouteContext = new("example.caravans", "CaravanRoute");

    private readonly Func<CaravanAnimal, CaravanRoute, CandidateEvaluationReading<int>> _evaluate;

    public ContributionMetadata Metadata { get; } = new();
    public CaravanAnimal Candidate { get; }
    public EvaluationRoleKey Role => PackRole;
    public EvaluationContextKey ContextKey => RouteContext;

    public RouteEvaluator(
        string ownerId, CaravanAnimal candidate,
        Func<CaravanAnimal, CaravanRoute, CandidateEvaluationReading<int>> evaluate)
    {
        Metadata.AssignIdentity(new ContributionId(ownerId, "ReviewPackAnimal"));
        Candidate = candidate;
        _evaluate = evaluate;
    }

    public CandidateEvaluationReading<int> Evaluate(CaravanRoute context) =>
        _evaluate(Candidate, context);
}
```

The capacity reading reports 15 kg of spare capacity, and the footing
provider vetoes the animal for the icy route. The planner prints both
readings and declines to recommend the animal. With the same animal and
`IsIcy: false`, the footing provider approves and the planner recommends it.
