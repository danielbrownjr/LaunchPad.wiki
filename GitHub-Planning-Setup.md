# GitHub planning setup

The GitHub connection can create issues, branches and repository files, but does **not** expose native label, milestone or Wiki administration. The native resources have now been configured through authenticated GitHub CLI/API access; see [milestones](https://github.com/danielbrownjr/LaunchPad/milestones), [labels](https://github.com/danielbrownjr/LaunchPad/labels), and [issue #25](https://github.com/danielbrownjr/LaunchPad/issues/25) for verification.

## Native milestones (no due dates)
- M0: Foundation and board verification
- M1: v0.1 Offline Launchpad
- M2: v0.2 Connected dashboard
- M3: v0.3 Departure experience and enclosure
- M4: v1.0 Authorized Simpro integration

Descriptions and exit criteria: [Roadmap](Roadmap).

## Custom labels
`type:feature`, `type:task`, `type:research`, `type:docs`;
`area:display`, `area:firmware`, `area:network`, `area:bridge`, `area:simpro`, `area:hardware`, `area:security`, `area:ux`;
`priority:high`, `priority:medium`, `priority:low`;
`blocked:approval`, `blocked:hardware`.

Preserve GitHub defaults when useful. Native milestone assignments and custom labels are applied to the existing backlog. Initial issue titles/body specify the planned M0–M4 stage.

## Wiki publication
The Markdown files in `docs/wiki/` are the editable canonical drafts. They do **not** create GitHub's separate native Wiki. The Wiki is enabled and these seven pages are synced with Wiki navigation links. The repository drafts remain the editable source; publication status text is reconciled here.

## Follow-up checklist
Verify native resources, issue assignments and Wiki links on subsequent updates. Avoid inventing due dates or representing demo data as live.
