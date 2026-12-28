<a href="https://blog.olig-homelab-2025.win/en/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-en-dark-still.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-en-light-still.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-en-dark.webp">
    <img src="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-en-light.webp" alt="Six Pi: a Kubernetes cluster at home, explained one failure at a time. On the right, the 3D rack with its six Raspberry Pis." width="100%">
  </picture>
</a>

[Version française](README.fr.md)

I run a Kubernetes cluster on six Raspberry Pis, in a rack at home. It hosts my services, I manage it from Git, and on [Six Pi](https://blog.olig-homelab-2025.win/en/) I write about what breaks and how I fix it.

Working on similar things, or just curious? [Let's connect on LinkedIn](https://www.linkedin.com/in/olivergreub/).

## Public projects

### [marketbot](https://github.com/YellowBeanie/marketbot)

A Telegram bot that sums up markets, macroeconomics and geopolitics. Python computes every figure, then a language model writes the text around them. If the model invents a single number, the text is rejected. An educational project, not financial advice.

Python, standard library only. AGPL-3.0 licence.

### [Cadence](https://github.com/YellowBeanie/cadence-gc-betterUI)

A self-hosted app for following your training from your own Garmin Connect data. Missing data stays missing: it never turns into a zero. The AI analysis describes workouts and never prescribes them. The interface is in French.

Next.js, SQLite and Docker. AGPL-3.0 licence.

### Contributions to [Shadowbroker](https://github.com/BigBodyCobain/Shadowbroker)

Two fixes merged into the project, for data that one thread modified while another was reading it: [#388](https://github.com/BigBodyCobain/Shadowbroker/pull/388) and [#389](https://github.com/BigBodyCobain/Shadowbroker/pull/389).

## The homelab

| | |
|---|---|
| **Machines** | Six Raspberry Pis: three for the control plane, three for the services |
| **Cluster** | k3s, with Traefik for routing and Longhorn for replicated storage |
| **Deployment** | ArgoCD, from Gitea repositories hosted at home |
| **Access** | Cloudflare Tunnel, with no port open on the router |
| **Monitoring** | VictoriaMetrics, VictoriaLogs and Grafana |

## From the blog

- [The Backup Copy Had Been Frozen for Five Days, and Nobody Knew](https://blog.olig-homelab-2025.win/articles/en/mirror-divergence/)
- [The Phantom Connector: Every Other Page in Error](https://blog.olig-homelab-2025.win/articles/en/phantom-connector/)
- [12 GB of Memory for a Program That Does Almost Nothing](https://blog.olig-homelab-2025.win/articles/en/longhorn-im-bloat/)
- [Sorting 26,000 Emails With an AI That Is Not Allowed to Decide](https://blog.olig-homelab-2025.win/articles/en/agent-tri-gmail-langgraph/)
- [Switching a Whole Cluster Off and On Again to Move the Rack](https://blog.olig-homelab-2025.win/articles/en/extinction-relance-cluster-gitops/)

[All articles](https://blog.olig-homelab-2025.win/en/#articles)
