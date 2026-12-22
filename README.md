# Axiom decisions: an agent skill

A skill that teaches an AI agent to plan organizational changes through [Axiom](https://devpost.com/software/axiom-wcidb6), the version-control app for decisions built on Atlassian Forge.

The agent branches your organization's current state, proposes a change, finds the conflicts, and asks a person to decide. It cannot approve or execute anything.

```mermaid
flowchart LR
  A[Read state] --> B[Branch] --> C[Propose] --> D[Test together] --> E[Solve] --> F[Open review]
  F --> G{{Person approves}} --> H{{Person executes}} --> I[Jira and Confluence]
  classDef person fill:#1f5eff,color:#fff,stroke:#1f5eff
  class G,H person
```

White steps are open to an agent. Blue steps need a signed-in person.

## What you need

- An Atlassian Cloud site that has both Jira and Confluence, with the Axiom app installed on them. Axiom is not on the Atlassian Marketplace; Codegeist judges have the install link in the entry's testing instructions, and anyone else can ask for one in this repository's issues.
- A site administrator who has turned on **Expose tools to MCP-compatible apps** for Axiom in Atlassian Administration.
- One visit to Axiom in Jira by a person, to choose a starting point.
- An MCP client that supports Streamable HTTP and OAuth.

## Install the skill

Clone it into your agent's skills folder. For Claude Code:

```sh
git clone https://github.com/moosacodes/axiom-decisions-skill ~/.claude/skills/axiom-decisions
```

Keep the folder name `axiom-decisions`, because it must match the skill's name. Any other agent that reads `SKILL.md` files can use the same folder. If yours does not, give it the text of [SKILL.md](SKILL.md) as instructions.

## Connect the MCP server

```
https://mcp.atlassian.com/forge/565218a8-ae8a-4689-afa5-3dbbc0628af1
```

Claude Code:

```sh
claude mcp add --transport http axiom https://mcp.atlassian.com/forge/565218a8-ae8a-4689-afa5-3dbbc0628af1
```

Then run `/mcp` and sign in. Clients that use a JSON file usually take:

```json
{
  "mcpServers": {
    "axiom": {
      "type": "http",
      "url": "https://mcp.atlassian.com/forge/565218a8-ae8a-4689-afa5-3dbbc0628af1"
    }
  }
}
```

## Authentication

Atlassian handles sign-in with OAuth. There is no Axiom API key, and nothing secret belongs in your configuration.

1. The first call without a token gets `401` and points the client to Atlassian's OAuth metadata.
2. The client opens a browser. You sign in to Atlassian, choose the site and approve the access.
3. The client keeps the token and sends it with each call.

The agent acts as you: it sees what your Atlassian account may see, and its work is recorded as an agent acting for you. To cut it off, remove the connection from your client and revoke the app in your Atlassian account settings.

## Try it

With the Meridian Payments demonstration loaded in Axiom, ask:

> Ledger, Checkout and Risk scoring each want to move their cutover 30 days earlier. Can all three happen? If not, show me what would work.

The agent should report that any two can happen but not all three, give the numbers, and offer plans. [Worked examples](references/workflows.md) show each call.

## Tools

| Read | Propose |
| --- | --- |
| `get-organizational-state` | `create-reality-branch` |
| `inspect-branch` | `propose-structured-change` |
| `calculate-semantic-diff` | `apply-alternative` |
| `validate-branch` | `rebase-branch` |
| `identify-missing-evidence` | `create-decision-pull-request` |
| `detect-merge-conflicts` | |
| `analyze-branch-interactions` | |
| `solve-alternative-reality` | |
| `check-review-status` | |
| `inspect-execution-plan` | |
| `get-decision-history` | |

Arguments, operation kinds and errors are in [references/tools.md](references/tools.md). What the server enforces is in [references/governance.md](references/governance.md).

## What has been tested

**Three real agents, 22 December 2026.** Three isolated AI agents (Claude Sonnet) each got this skill, one team's goal and the tools, and were not told about the others. Each plan was fine alone and in pairs. The third agent was told by the reply to its own save that its plan collided with the other two. It ran the solver, gave its person three options and stopped without choosing or opening a review. This used Axiom 3.13.0's action code on a local server with fictional data, not the live MCP endpoint. All 12 calls are in [examples/three-agents.json](examples/three-agents.json).

**The live endpoint, 21 December 2026.** An external OAuth client made the 14 calls in [examples/meridian-session.json](examples/meridian-session.json) against Axiom 3.12.0 through Atlassian MCP. It opened three proposals, found the conflict that exists only among all three, applied a plan and opened a review. Its attempt to write an approval was refused. That client was a script that followed this protocol, not an AI agent.

The connection steps for Claude Code and other clients follow the MCP standard but have not been tested one by one.

## Limits

- The solver tests a bounded set of combinations. Its plans are the best of that set, not a proven optimum.
- Plain-English changes cover a fixed set of patterns. Use `operations` for the rest.
- Cause-and-effect rules are assumptions declared in the model, not measurements.

## License

[MIT](LICENSE), for the contents of this repository. The Axiom app itself is separate and not included. Atlassian, Jira, Confluence and Forge are trademarks of Atlassian. This project is not affiliated with or endorsed by Atlassian.
