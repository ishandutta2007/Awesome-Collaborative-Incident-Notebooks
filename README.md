# Awesome-Collaborative-Incident-Notebooks

## Top Collaborative Incident Notebooks Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Live Incident War-Rooms, Executable Runbooks, Telemetry Notebooks, Postmortem Timelines & Real-Time SRE Collaboration*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Collaborative Incident Notebooks**. During production outages and SEV-1 war rooms, SREs and on-call responders rely on live collaborative notebooks to correlate metrics, logs, and traces, execute diagnostic queries, maintain real-time timelines, and convert investigation notes directly into blameless postmortems and executable runbooks.



**Examples** include Datadog Notebooks, Hex, Observable, JupyterHub, Grafana Explore, Honeycomb, Notion, Confluence, Slab, and HackMD (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for real-time collaborative Markdown war-room notes (`HedgeDoc`, `Etherpad`, `Outline`, `AFFiNE`), executable runbook notebooks (`Runme`, `JupyterLab`, `marimo`), telemetry exploration workspaces (`Grafana`, `SigNoz`, `HyperDX`), and open-source incident management platforms (`Dispatch`, `OneUptime`, `Keep`) — ideal for SREs, DevOps engineers, and incident commanders building transparent, self-hosted response workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Datadog Notebooks](https://datadoghq.com)** | Interactive telemetry-driven investigation and postmortem notebook allowing responders to combine live metrics, logs, traces, and Markdown commentary in real time. | Pro: $15/host/month (annual) | Free forever up to 5 hosts and 1-day metric retention; 14-day free trial for Pro/Enterprise features |
| **[Honeycomb (Query History & Boards)](https://honeycomb.io)** | High-cardinality observability workspace featuring shareable BubbleUp investigation boards, query permalinks, and collaborative incident debugging trails. | Pro: $150/month (up to 50M events/month) | Free forever up to 20M events/month, 100M time-series data points/month, and 2,000 EPS ingest rate |
| **[Grafana Cloud Explore & Incident](https://grafana.com)** | Hosted observability exploration and incident response suite uniting ad-hoc PromQL/LogQL/TraceQL queries, automated timelines, and post-incident reviews. | Pro: $19/month base + usage | Free forever up to 10K active metric series, 50 GB logs, 50 GB traces, 50 GB profiles/month, 14-day retention, and 3 active users |
| **[Hex](https://hex.tech)** | Collaborative SQL and Python investigation notebook used during data and infrastructure incidents to run ad-hoc root-cause queries and share live findings. | Professional: $36/editor/month | Free forever (Community) for solo use with small compute, up to 5 published apps, and 7-day version history |
| **[Observable](https://observablehq.com)** | Reactive JavaScript and SQL data analysis notebook enabling rapid visual anomaly investigation, latency distribution charting, and shareable incident reports. | Pro: $22/editor/month (annual) | Free forever with 50 min/month compute, 1 GB/month file attachments, and watermarked embeds |
| **[Notion](https://notion.so)** | Real-time multiplayer workspace widely used for live incident war-room timelines, structured postmortem templates, and searchable SRE runbook wikis. | Plus: $10/user/month (annual) | Free forever for solo (unlimited blocks); 2+ members capped at 1,000 blocks, 5 MB/file (512 MB total), 7-day history, and 10 guests |
| **[Atlassian Confluence](https://atlassian.com)** | Enterprise team documentation platform tightly integrated with Jira Service Management and Opsgenie for automated incident postmortems and runbooks. | Standard: $5.42/user/month | Free forever up to 10 users, 2 GB storage, and basic permissions (exceeding 10 users triggers 7-day Standard trial) |
| **[HackMD](https://hackmd.io)** | Real-time collaborative Markdown editor favored by engineering and security teams for fast, low-friction live incident note-taking and technical RFCs. | Basic/Prime: $5/user/month | Free forever with unlimited personal notes and up to 3 collaborators per note |
| **[Slab](https://slab.com)** | Modern team knowledge base and runbook hub integrating with Slack, GitHub, and observability tools to surface remediation guides during outages. | Startup: $6.67/user/month (annual) | Free forever up to 10 users, 10 MB/attachment, 90-day version history, and 10 standard integrations |
| **[Rootly](https://rootly.com)** | Dedicated SaaS incident management platform providing live collaborative timelines, Slack war-room synchronization, and automated postmortem generation. | Incident Response: $20/user/month | No permanent free tier; 14-day free trial with full platform access (pay-what-you-can from $1 for startups under 25 employees) |



## Open-Source GitHub Projects



- **[HedgeDoc (formerly CodiMD)](https://github.com)**  

  The open-source engine behind collaborative Markdown note-taking—ideal for instant, real-time multiplayer incident war-room logs, Mermaid diagrams, and postmortems.



- **[Grafana](https://github.com)**  

  Leading open-source observability workspace featuring **Grafana Explore** for ad-hoc metric, log, and trace correlation, split-screen debugging, and shareable dashboard snapshots.



- **[Runme](https://github.com)**  

  Executable Markdown runbook runner turning standard `README.md` and incident runbooks into interactive, terminal-backed notebooks for safe one-click remediation.



- **[JupyterLab & JupyterHub](https://github.com)**  

  Multi-user interactive computational notebook environment with built-in Yjs real-time collaboration (RTC) for live Python/Bash/SQL incident forensics.



- **[marimo](https://github.com)**  

  Reactive Python notebook stored as pure `.py` files—enabling deterministic, Git-versioned incident diagnostic notebooks and live operational tools.



- **[Dispatch (Netflix)](https://github.com)**  

  Netflix's open-source crisis and incident management orchestration framework that automatically spins up war-room channels, collaborative incident documents, and tracking tickets.



- **[OneUptime](https://github.com)**  

  Complete open-source observability and incident management platform combining status pages, on-call alerts, incident timelines, and postmortem workflows.



- **[Keep](https://github.com)**  

  Open-source AIOps and alert management platform enabling engineers to correlate noisy alerts, run automated diagnostic workflows, and document incident context.



- **[SigNoz](https://github.com)**  

  OpenTelemetry-native open-source APM and log exploration workspace built on ClickHouse for fast root-cause queries during live production incidents.



- **[HyperDX](https://github.com)**  

  Open-source observability platform uniting centralized logs, traces, metrics, and session replay into a collaborative debugging workspace.



- **[Outline](https://github.com)**  

  Fast, collaborative open-source team knowledge base featuring real-time multiplayer editing, slash commands, and Slack integration for SRE runbooks and postmortems.



- **[AFFiNE](https://github.com)**  

  Privacy-first, local-first open-source workspace combining structured Markdown documents, relational incident trackers, and infinite whiteboards for architecture debugging.



- **[Docmost](https://github.com)**  

  Self-hosted collaborative wiki and documentation workspace offering real-time multiplayer editing, permissions, and built-in diagramming for incident reviews.



- **[BookStack](https://github.com)**  

  Self-hosted, structured documentation platform organizing operational runbooks, service playbooks, and historical postmortems into searchable books.



- **[Etherpad](https://github.com)**  

  Battle-tested, ultra-low-latency open-source real-time collaborative text editor with color-coded author authorship and time-slider history for incident scribes.



- **[Excalidraw](https://github.com)**  

  End-to-end encrypted, multiplayer virtual whiteboard used during active incidents to sketch blast-radius diagrams and service dependency paths collaboratively.



- **[Alertmanager (Prometheus)](https://github.com)**  

  Foundational open-source alert deduplication, grouping, and routing engine linking firing alerts directly to runbook URLs and incident notebooks.



### Additional Strong Open-Source Options



- **[Mattermost](https://github.com)** and **[Zulip](https://github.com)** for self-hosted, persistent incident war-room chat channels with webhook integrations.

- **[Vikunja](https://github.com)** and **[Plane](https://github.com)** for tracking post-incident remediation action items and follow-up engineering tickets.

- **[Uptime Kuma](https://github.com)** for lightweight, self-hosted service availability monitoring and incident status notifications.

- **[Kubernetes Dashboard / k9s](https://github.com)** for rapid terminal-based cluster inspection referenced inside live incident runbooks.

- Many community **GitHub / GitLab Postmortem Templates** automating blameless review PRs from incident timelines.



**Frameworks for building custom systems**: Combine **HedgeDoc** (real-time war-room notebook), **Grafana Explore + SigNoz** (live telemetry queries), **Runme** (executable Markdown runbooks), **Netflix Dispatch** (incident orchestration), and **Outline** (postmortem repository) for a resilient, zero-lock-in Incident Notebook stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Incident war-room notebooks often contain sensitive stack traces, customer identifiers, and production credentials; enforce SSO (OIDC/SAML), RBAC, and automated secret scrubbing.

- Self-hosted incident tools must be deployed on isolated, highly available infrastructure separate from the primary production cluster they monitor so they remain accessible during major outages.



---



**Made for SREs, on-call engineers, incident commanders, and platform teams.**  

Let's make incident response and postmortems more collaborative, executable, and open.
