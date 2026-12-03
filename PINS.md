# Recommended pinned repositories

For the operator to apply in the GitHub web UI. The public GraphQL API has no
mutation for profile pins, so this file is the written plan, not a switch.
Order matters: GitHub shows pins in the order set, and the profile allows a
maximum of six.

| # | Repo | Rationale |
| --- | --- | --- |
| 1 | **evalmut** | The method the program grew from: mutation testing for eval graders, with the paper in-repo; the most-starred of these repos and the subject of the launch posts. |
| 2 | **deadgate** | A linter for CI checks that cannot fail, on PyPI. The merged HeyGen hyperframes fix started here. |
| 3 | **exposure-watch** | Does an AI agent beat plain code at known-exploited-vulnerability triage? A pre-registered held-out set of 57 pairs, a tie on correct answers, and only the agent pipeline with a skeptic gave no wrong answer. Also hosts the harness case study, docs/HARNESS.md. |
| 4 | **reference-fleet** | The answer key: six certified defect models plus the live audit board; the most self-explanatory demo of "measure the benchmark". |
| 5 | **agent-certlab** | Capability contracts for coding agents with replayable evidence: eight certifications, five of them earned entirely inside GitHub Actions. |
| 6 | **vac-protocol** | The trust layer over everything else: protocol, stdlib-only verifier, and the live registry (12 registered claims from 5 issuers, all my own repos; 11 accepted and replaying green weekly, model-drift/vac invalidated since the 2026-10-19 replay). |

vac-gate stays unpinned (it is linked from vac-protocol's README and the profile README's suite table).

## Current pins (as of 2026-12-03, before the UI change)

model-drift, evalmut, reference-fleet, vac-protocol, agent-graph, llm-gateway

Delta: unpin agent-graph, llm-gateway, and model-drift; add deadgate, exposure-watch, and agent-certlab; reorder as above. Pins are applied only in the browser.

## How to apply

Profile pins are settable only in the web UI:

1. Go to <https://github.com/egnaro9>, then **Customize your pins**.
2. Check exactly: evalmut, deadgate, exposure-watch, reference-fleet,
   agent-certlab, vac-protocol. Save.
3. Drag the pinned cards into the order above (GitHub supports drag-to-reorder
   after saving).

Verify the result from the CLI (read-only, this does work):

```sh
gh api graphql -f query='query { user(login: "egnaro9") { pinnedItems(first: 6, types: REPOSITORY) { nodes { ... on Repository { name } } } } }' --jq '.data.user.pinnedItems.nodes[].name'
```

Expected output, in order:

```
evalmut
deadgate
exposure-watch
reference-fleet
agent-certlab
vac-protocol
```
