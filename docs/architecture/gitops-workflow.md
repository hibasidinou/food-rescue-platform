# Gitops workflow

Schéma cible proposé, non déployé. Voir ADR pour les contraintes et limites.

```mermaid
flowchart LR
 D[Développeur] --> PR[PR code]
 PR --> CI[Tests et build]
 CI --> SC[Scan bloquant]
 SC -->|Succès et événement autorisé| REG[Docker Hub tag SHA / digest]
 REG --> P[PR manifests]
 P -->|Review et merge| G[Git état désiré]
 G --> AR[Argo CD]
 AR --> K[K3s]
 REG --> K
 K --> OBS[Prometheus / Grafana / Loki / Hubble]
 R[Git revert release] --> G
```
