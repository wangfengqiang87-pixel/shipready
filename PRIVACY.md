# ShipReady Privacy Policy

Last updated: December 1, 2026

ShipReady is a Forge app for Jira Cloud, developed by Fengqiang Wang ("the developer").

## What data the app accesses

When installed on a Jira Cloud site, ShipReady reads — at runtime, through Atlassian Forge APIs and only with the scopes `read:jira-work` and `read:jira-user` — the following data of that site's projects:

- Fix versions (names, release dates, released/archived status)
- Issues in those versions: keys, summaries, issue types, statuses, priorities, assignees' display names, due dates, last-updated timestamps, issue links, and subtasks

This data is used solely to compute the release readiness score, risk list, and release notes shown inside Jira and returned by the app's Rovo agent and MCP tools.

## Storage and transfer

ShipReady does **not** store, copy, or transmit any of this data anywhere. It keeps no database, uses no external servers, and performs no network egress. All processing happens inside the Atlassian cloud, in memory, at the moment a page, panel, agent, or tool request is made.

## Personal data

ShipReady does not store personal data. An assignee's display name may appear in a readiness report exactly as it appears in Jira itself; nothing is retained after the report is produced.

## Changes

Updates to this policy will be published in this document with a new "last updated" date.

## Contact

Questions about this policy: wfqwifi@gmail.com
