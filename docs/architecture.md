# Organisation cible — homelab

Diagramme **cible**, non implémenté et volontairement générique.

```mermaid
flowchart TB
  A[Box / routeur] --> B[Commutateur]
  B --> C[Hôte de virtualisation]
  B --> D[NAS / sauvegardes]
  C --> E[Services réseau: DNS, DHCP]
  C --> F[Services applicatifs]
  C --> G[Supervision]
  D --> H[Copies hors site]
```

## Rôles

| Élément | Rôle | État |
| --- | --- | --- |
| Réseau | segmentation et adressage | non documenté |
| Hôte de virtualisation | héberge les machines | non documenté |
| Services réseau | DNS, DHCP | non documenté |
| Supervision | état des machines et services | non documenté |
| Sauvegardes | copies et restauration | non documenté |

## Règle

Aucune adresse réelle, aucun identifiant et aucune clé ne figurent dans ce dépôt.
