<p align="center">
  <img src="assets/banner.svg" alt="Awesome Collaborative Incident Notebooks Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Collaborative-Incident-Notebooks/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Collaborative-Incident-Notebooks?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ðŸš¨ Awesome Collaborative Incident Notebooks

## ðŸ§­ Top Collaborative Incident Notebooks, Executable Runbooks & SRE War-Room Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Live Incident War-Rooms, Executable Runbooks, Telemetry Notebooks, Postmortem Timelines & Real-Time SRE Collaboration*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Collaborative Incident Notebooks**. During production outages and SEV-1 war rooms, SREs and on-call responders rely on live collaborative notebooks to correlate metrics, logs, and traces, execute diagnostic queries, maintain real-time timelines, and convert investigation notes directly into blameless postmortems and executable runbooks.



**Examples** include Datadog Notebooks, Hex, Observable, JupyterHub, Grafana Explore, Honeycomb, Notion, Confluence, Slab, and HackMD (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for real-time collaborative Markdown war-room notes (`HedgeDoc`, `Etherpad`, `Outline`, `AFFiNE`), executable runbook notebooks (`Runme`, `JupyterLab`, `marimo`), telemetry exploration workspaces (`Grafana`, `SigNoz`, `HyperDX`), and open-source incident management platforms (`Dispatch`, `OneUptime`, `Keep`) â€” ideal for SREs, DevOps engineers, and incident commanders building transparent, self-hosted response workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## ðŸ“‹ Table of Contents

- [ðŸ“ˆ Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [â˜ï¸ SaaS/Hosted Platforms](#ï¸-saashosted-platforms)
- [ðŸ› ï¸ Open-Source GitHub Projects](#ï¸-open-source-github-projects)
- [ðŸ¤ How to Contribute](#-how-to-contribute)
- [â­ Star History](#-star-history)
- [ðŸ’– Support](#-support)
- [âš ï¸ Disclaimer](#ï¸-disclaimer)



## ðŸ“ˆ Sector Overview & Market Dynamics

The **Collaborative Incident Notebooks, Observability & Incident Management** ecosystem sits at the intersection of IT Observability ($3.35Bâ€“$11.91B in 2026, growing at 12â€“15% CAGR) and Incident Management Software (~$2.46B in 2026). The sector exhibits a **hybrid market structure**: **moderately concentrated at the enterprise core**â€”where giants like Datadog, Atlassian, and Grafana Labs command large-scale deploymentsâ€”yet **heavily fragmented across the collaborative workspace and niche triage layer**, where OpenTelemetry standards and API-first integrations keep barriers low for specialized SaaS and open-source tools.

## â˜ï¸ SaaS/Hosted Platforms

| Platform | Description | Company Size (Valuation / Revenue) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Notebooks](https://datadoghq.com)** | Interactive telemetry-driven investigation and postmortem notebook allowing responders to combine live metrics, logs, traces, and Markdown commentary in real time. | ~$45Bâ€“$60B market cap ($4.28B TTM rev) | Pro: $15/host/month (annual) | Free forever up to 5 hosts and 1-day metric retention; 14-day free trial for Pro/Enterprise features |
| **[Atlassian Confluence](https://atlassian.com)** | Enterprise team documentation platform tightly integrated with Jira Service Management and Opsgenie for automated incident postmortems and runbooks. | ~$34Bâ€“$41B market cap ($6.91B TTM rev) | Standard: $5.42/user/month | Free forever up to 10 users, 2 GB storage, and basic permissions (exceeding 10 users triggers 7-day Standard trial) |
| **[Notion](https://notion.so)** | Real-time multiplayer workspace widely used for live incident war-room timelines, structured postmortem templates, and searchable SRE runbook wikis. | ~$11B valuation (~$750M+ ARR) | Plus: $10/user/month (annual) | Free forever for solo (unlimited blocks); 2+ members capped at 1,000 blocks, 5 MB/file (512 MB total), 7-day history, and 10 guests |
| **[Grafana Cloud Explore & Incident](https://grafana.com)** | Hosted observability exploration and incident response suite uniting ad-hoc PromQL/LogQL/TraceQL queries, automated timelines, and post-incident reviews. | ~$9B valuation ($600M+ ARR) | Pro: $19/month base + usage | Free forever up to 10K active metric series, 50 GB logs, 50 GB traces, 50 GB profiles/month, 14-day retention, and 3 active users |
| **[Hex](https://hex.tech)** | Collaborative SQL and Python investigation notebook used during data and infrastructure incidents to run ad-hoc root-cause queries and share live findings. | ~$1.2B valuation ($272M raised) | Professional: $36/editor/month | Free forever (Community) for solo use with small compute, up to 5 published apps, and 7-day version history |
| **[Honeycomb (Query History & Boards)](https://honeycomb.io)** | High-cardinality observability workspace featuring shareable BubbleUp investigation boards, query permalinks, and collaborative incident debugging trails. | ~$480M valuation (~$15Mâ€“$45M+ est. rev) | Pro: $150/month (up to 50M events/month) | Free forever up to 20M events/month, 100M time-series data points/month, and 2,000 EPS ingest rate |
| **[Observable](https://observablehq.com)** | Reactive JavaScript and SQL data analysis notebook enabling rapid visual anomaly investigation, latency distribution charting, and shareable incident reports. | ~$46Mâ€“$48M total funding (Private) | Pro: $22/editor/month (annual) | Free forever with 50 min/month compute, 1 GB/month file attachments, and watermarked embeds |
| **[Rootly](https://rootly.com)** | Dedicated SaaS incident management platform providing live collaborative timelines, Slack war-room synchronization, and automated postmortem generation. | ~$15.2M total funding (~$8M est. rev) | Incident Response: $20/user/month | No permanent free tier; 14-day free trial with full platform access (pay-what-you-can from $1 for startups under 25 employees) |
| **[Slab](https://slab.com)** | Modern team knowledge base and runbook hub integrating with Slack, GitHub, and observability tools to surface remediation guides during outages. | ~$10Mâ€“$15M est. funding (Private) | Startup: $6.67/user/month (annual) | Free forever up to 10 users, 10 MB/attachment, 90-day version history, and 10 standard integrations |
| **[HackMD](https://hackmd.io)** | Real-time collaborative Markdown editor favored by engineering and security teams for fast, low-friction live incident note-taking and technical RFCs. | Bootstrapped / lightly funded (Private) | Basic/Prime: $5/user/month | Free forever with unlimited personal notes and up to 3 collaborators per note |



## ðŸ› ï¸ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[Excalidraw](https://github.com/excalidraw/excalidraw)** [![GitHub stars](https://img.shields.io/github/stars/excalidraw/excalidraw?style=social&color=white)](https://github.com/excalidraw/excalidraw/stargazers)  
  End-to-end encrypted, multiplayer virtual whiteboard used during active incidents to sketch blast-radius diagrams and service dependency paths collaboratively.

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Lightweight, self-hosted service availability monitoring and incident status notification tool with instant alerting integrations.

- **[AFFiNE](https://github.com/toeverything/AFFiNE)** [![GitHub stars](https://img.shields.io/github/stars/toeverything/AFFiNE?style=social&color=white)](https://github.com/toeverything/AFFiNE/stargazers)  
  Local-first, open-source collaborative workspace combining docs, whiteboards, and databases for incident war-room notes and postmortems.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Leading open-source observability workspace featuring **Grafana Explore** for ad-hoc metric, log, and trace correlation, split-screen debugging, and shareable dashboard snapshots.

- **[Outline](https://github.com/outline/outline)** [![GitHub stars](https://img.shields.io/github/stars/outline/outline?style=social&color=white)](https://github.com/outline/outline/stargazers)  
  Fast, real-time collaborative team knowledge base and wiki widely used by SRE teams for structured postmortem repositories and runbooks.

- **[Mattermost](https://github.com/mattermost/mattermost)** [![GitHub stars](https://img.shields.io/github/stars/mattermost/mattermost?style=social&color=white)](https://github.com/mattermost/mattermost/stargazers)  
  Self-hosted, persistent incident war-room chat platform with built-in Playbooks for automated incident checklists and timeline tracking.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native observability platform unifying logs, metrics, and traces for rapid root-cause investigation.

- **[Zulip](https://github.com/zulip/zulip)** [![GitHub stars](https://img.shields.io/github/stars/zulip/zulip?style=social&color=white)](https://github.com/zulip/zulip/stargazers)  
  Open-source threaded team chat ideal for organizing parallel incident investigation streams without losing context in noisy war rooms.

- **[marimo](https://github.com/marimo-team/marimo)** [![GitHub stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Reactive Python notebook stored as pure `.py` filesâ€”enabling deterministic, Git-versioned incident diagnostic notebooks and live operational tools.

- **[Etherpad](https://github.com/ether/etherpad-lite)** [![GitHub stars](https://img.shields.io/github/stars/ether/etherpad-lite?style=social&color=white)](https://github.com/ether/etherpad-lite/stargazers)  
  Classic, ultra-low-latency real-time collaborative text editor for instant, zero-friction incident war-room scribing.

- **[JupyterLab & JupyterHub](https://github.com/jupyterlab/jupyterlab)** [![GitHub stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Multi-user interactive computational notebook environment with built-in Yjs real-time collaboration (RTC) for live Python/Bash/SQL incident forensics.

- **[Keep](https://github.com/keephq/keep)** [![GitHub stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Open-source AIOps and alert management platform enabling engineers to correlate noisy alerts, run automated diagnostic workflows, and document incident context.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source observability platform built on ClickHouse and OpenTelemetry for fast log, trace, and session replay debugging during incidents.

- **[Alertmanager (Prometheus)](https://github.com/prometheus/alertmanager)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Foundational open-source alert deduplication, grouping, and routing engine linking firing alerts directly to runbook URLs and incident notebooks.

- **[OneUptime](https://github.com/OneUptime/oneuptime)** [![GitHub stars](https://img.shields.io/github/stars/OneUptime/oneuptime?style=social&color=white)](https://github.com/OneUptime/oneuptime/stargazers)  
  Complete open-source observability and incident management platform combining status pages, on-call alerts, incident timelines, and postmortem workflows.

- **[HedgeDoc (formerly CodiMD)](https://github.com/hedgedoc/hedgedoc)** [![GitHub stars](https://img.shields.io/github/stars/hedgedoc/hedgedoc?style=social&color=white)](https://github.com/hedgedoc/hedgedoc/stargazers)  
  The open-source engine behind collaborative Markdown note-takingâ€”ideal for instant, real-time multiplayer incident war-room logs, Mermaid diagrams, and postmortems.

- **[Dispatch (Netflix)](https://github.com/Netflix/dispatch)** [![GitHub stars](https://img.shields.io/github/stars/Netflix/dispatch?style=social&color=white)](https://github.com/Netflix/dispatch/stargazers)  
  Netflix's open-source crisis and incident management orchestration framework that automatically spins up war-room channels, collaborative incident documents, and tracking tickets.

- **[Runme](https://github.com/stateful/runme)** [![GitHub stars](https://img.shields.io/github/stars/stateful/runme?style=social&color=white)](https://github.com/stateful/runme/stargazers)  
  Executable Markdown runbook runner turning standard `README.md` and incident runbooks into interactive, terminal-backed notebooks for safe one-click remediation.

**Frameworks for building custom systems**: Combine **HedgeDoc** (real-time war-room notebook), **Grafana Explore + SigNoz** (live telemetry queries), **Runme** (executable Markdown runbooks), **Netflix Dispatch** (incident orchestration), and **Outline** (postmortem repository) for a resilient, zero-lock-in Incident Notebook stack.

## ðŸ¤ How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1â€“2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## â­ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Collaborative-Incident-Notebooks&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Collaborative-Incident-Notebooks&type=date&legend=top-left)

## ðŸ’– Support

Thank you for exploring **Awesome Collaborative Incident Notebooks**! If you find this curated list helpful for your SRE workflows, incident war rooms, or postmortem processes, please consider:
- â­ **Starring** this repository
- ðŸ´ **Forking** and contributing new tools or updates
- ðŸ“¢ **Sharing** it with your engineering and DevOps community
- â˜• **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## âš ï¸ Disclaimer

- This is a **community-curated** list â€” not exhaustive and not an endorsement.
- Incident war-room notebooks often contain sensitive stack traces, customer identifiers, and production credentials; enforce SSO (OIDC/SAML), RBAC, and automated secret scrubbing.
- Self-hosted incident tools must be deployed on isolated, highly available infrastructure separate from the primary production cluster they monitor so they remain accessible during major outages.

---

**Made for SREs, on-call engineers, incident commanders, and platform teams.**  
