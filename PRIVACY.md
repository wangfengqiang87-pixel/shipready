# ShipReady Privacy Policy

Last updated: December 1, 2026

ShipReady is a Forge app for Jira Cloud, developed by Fengqiang Wang ("the developer").

## What data the app accesses

When installed on a Jira Cloud site, ShipReady reads data at runtime, through Atlassian Forge APIs, using exactly the five read-only scopes declared in its manifest — no others:

- **`read:jira-work`** — the site's projects' fix versions (names, release dates, released/archived status) and the issues in those versions: keys, summaries, issue types, statuses, priorities, due dates, last-updated timestamps, issue links, and subtasks.
- **`read:jira-user`** — basic Jira user information, such as the account IDs and display names of issue assignees, used to attribute issues and blockers to their owners.
- **`read:graph:issue:jira`** — through the Atlassian Teamwork Graph, the Jira work items (key, summary, link) assigned to a given user.
- **`read:graph:issue-status:jira`** — through the Teamwork Graph, the status of those work items, so the app can tell open work from completed work.
- **`read:graph:user:atlassian`** — through the Teamwork Graph, resolving an Atlassian user identity so that user's assigned work items can be looked up.

This data is used solely to compute the release readiness score, risk list, and release notes shown inside Jira and returned by the app's Rovo agent and MCP tools.

### Teamwork Graph and blocker ownership (blocker-load)

One feature goes beyond the version being assessed. When you ask who owns a release's blockers (the `blocker-load` action), ShipReady reads — through the Teamwork Graph, for each owner of an open blocker — that person's open Jira work items **across the whole site, not just the project or version being assessed**, in order to count and list what else that owner is carrying. The lookup is permission-filtered (it runs as the requesting user, so it only ever returns work items that user is allowed to see), is capped at 50 items per owner, and only the count plus up to five other open items (key, summary, status) appear in the report. If the graph cannot be read, the feature returns the blocker list without the workload and says so.

## Storage and transfer

ShipReady does **not** store, copy, or transmit any of this data anywhere. It keeps no database, uses no external servers, and performs no network egress. All processing happens inside the Atlassian cloud, in memory, at the moment a page, panel, agent, or tool request is made.

## Personal data

ShipReady does not store personal data. An assignee's display name may appear in a readiness report exactly as it appears in Jira itself; nothing is retained after the report is produced.

## Changes

Updates to this policy will be published in this document with a new "last updated" date.

## Contact

Questions about this policy: wfqwifi@gmail.com
