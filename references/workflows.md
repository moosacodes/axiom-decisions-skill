# Workflows

The first example is a real run against Axiom 3.12.0 on 21 December 2026, by an external OAuth client. [The recorded calls and replies](../examples/meridian-session.json) are in this repository. Meridian Payments is fictional demonstration data. Ids will differ on your site.

## 1. Three plans that hold alone and fail together

> Three teams each want to move their cutover 30 days earlier. Can they?

**Read the state.** `get-organizational-state` lists `svc_ledger`, `svc_checkout` and `svc_risk`, a core on-call rotation with 5 engineers, and one assumption that matters here: each month a cutover moves forward adds one engineer of on-call load.

**Propose each plan on its own branch.** Repeat for each service:

```json
{ "tool": "create-reality-branch", "arguments": { "name": "Agent: ledger first" } }
```

```json
{
  "tool": "propose-structured-change",
  "arguments": {
    "branchId": "br_bc8e38d58150432a",
    "operations": "[{\"kind\":\"adjustField\",\"target\":\"svc_ledger\",\"field\":\"cutover\",\"by\":-30}]"
  }
}
```

Each one returns `validated_on_assumptions`.

**Test them together.** `analyze-branch-interactions` evaluates all 7 combinations:

> 1 smallest conflicting group among 3 open proposals. Every smaller part of each group is fine.
>
> Total on call load for Core on-call rotation is 6. On-call load limit requires it to be at most Core on-call rotation engineers (5).

**Look for a way through.** `solve-alternative-reality` with the three ids in `branchIds`:

> 436 of 500 tested futures clear every hard constraint.

| Objective | Plan |
| --- | --- |
| `protect_dates` | Add 1 on-call engineer, 5 to 6 |
| `protect_teams` | Move Risk scoring back to its original date |
| `least_change` | Add 1 on-call engineer, 5 to 6 |

**Tell the person.** For example:

> Any two of these can happen, but not all three. Together they need 6 on-call engineers and there are 5. You can add one engineer and keep all three dates, or leave Risk scoring where it was. Both rest on the assumption that each month forward adds one engineer of load. Which do you prefer?

**Commit the choice and ask for a decision.** `apply-alternative` with the chosen `objective` and the same `branchIds` creates a combined proposal. `create-decision-pull-request` opens the review. `check-review-status` then says:

> A designated reviewer has not approved it.

Stop there. A person approves and executes in Axiom.

## 2. A refused approval

In the same run the client tried to approve its own work:

```json
[{ "kind": "setField", "target": "svc_ledger", "field": "approvalStatus", "value": "approved" }]
```

```json
{
  "ok": false,
  "error": {
    "code": "REJECTED",
    "message": "approvalStatus is protected. It is recorded by an approval or evidence step, not by a proposal."
  }
}
```

Nothing changed. Do not look for another route.

## 3. A plan that is unverified

1. `propose-structured-change` returns `unverified`.
2. `identify-missing-evidence` names each missing fact and its owner.
3. Tell the person who must confirm what. They record it in Axiom.
4. `validate-branch` again.

Do not report the plan as fine because nothing failed.

## 4. Reality moved

1. A reply has `reality.behind: true`, or an error has code `REBASE_REQUIRED`.
2. `rebase-branch` with the `branchId`. With no overlap, it is done.
3. With overlap, nothing changes and each conflict lists its `choices`. Show them to the person.
4. Call `rebase-branch` again with `choices`, using the exact keys and values returned.
5. Read the new verdict. It can differ from the old one.
