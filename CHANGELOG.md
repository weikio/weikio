# Changelog

The first Weik.io installation went into production in January 2018, four years before release 2022.1, and the team has published open source on GitHub since 2019. Each release has its notes on weik.io, with the files, the images and the upgrade command. The notes of 2026.2.0 say how 2026.2 is installed next to a 2026.1 installation or in its place.

| Release | Published | Highlights | Notes |
|---|---|---|---|
| 2026.2.8 | 31 December 2026 | An apply that would replace an integration of another kind under the same name is now refused. YamlDotNet 18.1.2 fixes the high-severity vulnerability GHSA-r5w3-c3gf-w53h. | [Release notes](https://weik.io/releases/2026.2.8) |
| 2026.2.7 | 14 December 2026 | A transfer that would use one remote for both its source and its destination is now refused. Microsoft.Bcl.Cryptography 10.0.16 fixes the high-severity vulnerability GHSA-jhxf-6qff-p2jg. | [Release notes](https://weik.io/releases/2026.2.7) |
| 2026.2.6 | 8 December 2026 | Windows agents that can run a gateway, as Linux agents can. | [Release notes](https://weik.io/releases/2026.2.6) |
| 2026.2.5 | 2 December 2026 | A certificate revocation list that the hub serves, and changes to how API keys and passwords work. | [Release notes](https://weik.io/releases/2026.2.5) |
| 2026.2.4 | 17 November 2026 | Backups on a hub of several servers that list the agent credentials that no longer work on any of its servers, and a limit on how much memory incoming telemetry can use on each hub server. | [Release notes](https://weik.io/releases/2026.2.4) |
| 2026.2.3 | 9 November 2026 | API keys that can have all of their owner's access, and .NET 10.0.14 in every image, which fixes a high-severity advisory. | [Release notes](https://weik.io/releases/2026.2.3) |
| 2026.2.2 | 1 November 2026 | Agents on Windows Server with a signed installer, run records for every schedule, telemetry retention and build memory as installation settings, CloudEvents on every channel with a sink, and a rollback that says what it erases before it moves anything. | [Release notes](https://weik.io/releases/2026.2.2) |
| 2026.2.1 | 28 October 2026 | Security headers and cookie handling on the gateway, agents that stop what they run after a day without Weik.io, and backend memory that stays level on Weik.io servers that run for weeks. | [Release notes](https://weik.io/releases/2026.2.1) |
| 2026.2.0 | 24 October 2026 | Camel integrations as versioned folders in Git, managed file transfer, API management, events, logs, metrics and traces, and installations on one server or on as many as you need. | [Release notes](https://weik.io/releases/2026.2.0) |
| 2026.1 | July 2026 | Running a route of an integration flow by hand from the UI, the CLI and the API, and the CLI as a native binary with install scripts. | [Release notes](https://weik.io/releases/2026.1) |
| 2025.2 | November 2025 | Event subscriptions and event channels with their own pages in the UI, variables with Dapr secrets, database change tracking and webhooks. | [Release notes](https://weik.io/releases/2025.2) |
| 2025.1 | January 2025 | More parameters for OpenID Connect authentication in API management. | [Release notes](https://weik.io/releases/2025.1) |
| 2024.3 | December 2024 | API management 1.0.0, projects for integration flows and file transfers, and the move to .NET 8. | [Release notes](https://weik.io/releases/2024.3) |
| 2024.2 | 2024 | A log viewer for file transfers, entity store search in the UI and the CLI, and a UI for WebJobs. | [Release notes](https://weik.io/releases/2024.2) |
| 2024.1 | 2024 | Arguments and filters for file transfers, faster entity store search and steadier WebJobs. | [Release notes](https://weik.io/releases/2024.1) |
| 2023.3 | 2023 | The first working version of managed file transfer, Azure Key Vault for its credentials and Apache Camel 4.0.0. | [Release notes](https://weik.io/releases/2023.3) |
| 2023.2 | 2023 | Further work on managed file transfer and the entity store, and agents that run flows. | [Release notes](https://weik.io/releases/2023.2) |
| 2023.1 | 2023 | WebJobs for background tasks, interactive notebooks, agents as Windows services and proxy agents. | [Release notes](https://weik.io/releases/2023.1) |
| 2022.1 | 2022 | The earliest release in these notes, with agents, integration flows and event-driven integrations. | [Release notes](https://weik.io/releases/2022.1) |

https://weik.io/company has the timeline, and what's coming is on https://weik.io/roadmap.
