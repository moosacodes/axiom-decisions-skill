# Tools

Sixteen tools, protocol `axiom-decision-protocol/2`. **Bold** arguments are required. When `branchId` is optional and left out, Axiom uses the most recently updated open proposal, so pass it whenever more than one is open.

## Read

| Tool | Arguments | Returns |
| --- | --- | --- |
| `get-organizational-state` | `query` | Objects with ids and fields, policies in plain English, cause-and-effect assumptions, conflicts, missing evidence, open proposals |
| `inspect-branch` | `branchId` | Changes, consequences, conflicts with facts, checks, assumptions, whether reality moved |
| `calculate-semantic-diff` | `branchId` | What the proposal changes directly, and what those changes cause |
| `validate-branch` | `branchId` | The verdict and all nine organizational checks |
| `identify-missing-evidence` | `branchId` | Facts nobody has supplied, and who owns them |
| `detect-merge-conflicts` | **`leftId`**, **`rightId`** | Conflicts that exist only when the two are combined, and concurrent edits |
| `analyze-branch-interactions` | none | The smallest conflicting groups among up to six open proposals |
| `solve-alternative-reality` | `branchId` or `branchIds` | Ranked plans, the least that works on each lever, or why nothing works |
| `check-review-status` | **`reviewId`** | Status, what it waits for, reviewer comments |
| `inspect-execution-plan` | **`reviewId`** | The live writes a person could authorize. It performs none |
| `get-decision-history` | none | Snapshots, reviews, executions, audit events, and whether the audit chain is intact |

## Write a proposal

These change proposals inside Axiom. None of them changes Jira or Confluence.

| Tool | Arguments | Does |
| --- | --- | --- |
| `create-reality-branch` | **`name`** | Opens an isolated proposal on current reality |
| `propose-structured-change` | `branchId`, and `text` or `operations` | Commits a change and returns the verdict |
| `apply-alternative` | **`objective`**, `branchId` or `branchIds` | Commits a solver plan. For a combination it first creates a combined proposal |
| `rebase-branch` | `branchId`, `choices` | Replays the proposal on current reality. If both changed the same thing it lists choices and changes nothing |
| `create-decision-pull-request` | `branchId`, `title` | Opens a review tied to one exact version. It approves nothing |

`branchIds` is a comma-separated string of two to six ids. `objective` is `protect_dates`, `protect_money`, `protect_teams` or `least_change`. Only use one the solver returned. `choices` is a JSON string that maps each conflict `key` to one of its listed choices.

There is no approve tool and no execute tool.

## Operations

`operations` is a JSON array passed as a string.

| Kind | Fields |
| --- | --- |
| `setField` | `target`, `field`, `value` |
| `adjustField` | `target`, `field`, `by` (a number; days for dates) |
| `addEntity` | `entity`: `id`, `type`, `name`, `fields` |
| `removeEntity` | `target` |
| `addRelation` | `relation`: `type`, `from`, `to` |
| `removeRelation` | `target`, the relation's id |
| `setRelationField` | `target`, `field`, `value` |

If you do not have a relation's id, use `text` or ask a person to change it in Axiom.

A policy is an object too:

```json
[{
  "kind": "addEntity",
  "entity": {
    "id": "pol_freeze",
    "type": "policy",
    "name": "No cutover after October",
    "fields": {
      "rule": {
        "scope": { "type": "service" },
        "assert": { "left": { "field": "cutover" }, "op": "<=", "right": { "value": "2027-10-31" } }
      }
    }
  }
}]
```

A proposal cannot loosen a policy that judges it. The version in force applies until the change is executed.

## Errors

A refusal is a normal reply with `ok: false`. Nothing changed.

| `error.code` | What to do |
| --- | --- |
| `IDENTITY_REQUIRED` | Sign in with an Atlassian account that can use the site |
| `NOT_READY` | A person opens Axiom once in Jira or Confluence and picks a starting point |
| `NOT_FOUND` | Call `get-organizational-state` for current ids |
| `REBASE_REQUIRED` | Call `rebase-branch` |
| `REJECTED` | Fix what `error.message` names and try once more. Then ask the person |
