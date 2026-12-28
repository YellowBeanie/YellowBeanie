<a href="https://blog.olig-homelab-2025.win/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-fr-dark-still.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-fr-light-still.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-fr-dark.webp">
    <img src="https://github.com/YellowBeanie/YellowBeanie/raw/main/assets/banner-fr-light.webp" alt="Six Pi : un cluster Kubernetes à la maison, expliqué panne par panne. À droite, le rack en 3D avec ses six Raspberry Pi." width="100%">
  </picture>
</a>

[English version](README.md)

Je fais tourner un cluster Kubernetes sur six Raspberry Pi, dans un rack à la maison. J'y héberge mes services, je le pilote depuis Git, et je raconte sur [Six Pi](https://blog.olig-homelab-2025.win/) ce qui tombe en panne et comment je le répare.

Vous travaillez sur des sujets proches, ou vous êtes simplement curieux ? [Retrouvons-nous sur LinkedIn](https://www.linkedin.com/in/olivergreub/).

## Projets publics

### [marketbot](https://github.com/YellowBeanie/marketbot)

Un bot Telegram qui résume les marchés, la macroéconomie et la géopolitique. Python calcule tous les chiffres, puis un modèle de langage rédige le texte autour. Si le modèle invente un seul nombre, le texte est rejeté. Projet pédagogique, sans conseil financier.

Python, bibliothèque standard uniquement. Licence AGPL-3.0.

### [Cadence](https://github.com/YellowBeanie/cadence-gc-betterUI)

Une application auto-hébergée pour suivre son entraînement à partir de ses données Garmin Connect. Une donnée absente reste absente : elle ne devient jamais un zéro. L'analyse par IA décrit les séances, elle n'en prescrit pas.

Next.js, SQLite et Docker. Licence AGPL-3.0.

### Contributions à [Shadowbroker](https://github.com/BigBodyCobain/Shadowbroker)

Deux corrections intégrées au projet, sur des données modifiées par un fil d'exécution pendant qu'un autre les lisait : [#388](https://github.com/BigBodyCobain/Shadowbroker/pull/388) et [#389](https://github.com/BigBodyCobain/Shadowbroker/pull/389).

## Le homelab

| | |
|---|---|
| **Machines** | Six Raspberry Pi : trois pour le plan de contrôle, trois pour les services |
| **Cluster** | k3s, avec Traefik pour le routage et Longhorn pour le stockage répliqué |
| **Déploiement** | ArgoCD, à partir de dépôts Gitea hébergés sur place |
| **Accès** | Cloudflare Tunnel, sans port ouvert sur la box |
| **Supervision** | VictoriaMetrics, VictoriaLogs et Grafana |

## À lire sur le blog

- [La copie de secours était figée depuis cinq jours, et personne ne le savait](https://blog.olig-homelab-2025.win/articles/mirror-divergence/)
- [Le connecteur fantôme : une page sur deux en erreur](https://blog.olig-homelab-2025.win/articles/phantom-connector/)
- [12 Go de mémoire pour un programme qui ne fait presque rien](https://blog.olig-homelab-2025.win/articles/longhorn-im-bloat/)
- [Trier 26 000 mails avec une IA qui n'a pas le droit de décider](https://blog.olig-homelab-2025.win/articles/agent-tri-gmail-langgraph/)
- [Éteindre et rallumer un cluster entier pour déménager le rack](https://blog.olig-homelab-2025.win/articles/extinction-relance-cluster-gitops/)

[Tous les articles](https://blog.olig-homelab-2025.win/#articles)
