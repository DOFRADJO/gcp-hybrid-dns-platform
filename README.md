# Plateforme DNS interne redondante sur GCP

Joindre une machine par son nom (`printer.office.dtambou`) plutôt que par son adresse IP, **même quand un serveur DNS tombe**.

Le projet construit la même plateforme en plusieurs versions, de l'installation manuelle à Kubernetes, pour mesurer ce que chaque outil apporte.

## Architecture

```mermaid
flowchart TB
  subgraph vpc["VPC privé : 10.10.0.0/24"]
    client["Machine du réseau"]
    ns1["ns1, primaire<br/>us-central1-a"]
    ns2["ns2, secondaire<br/>us-central1-b"]
  end
  cdns["Cloud DNS<br/>zone de transfert"]

  client -->|office.dtambou| cdns
  cdns --> ns1
  cdns --> ns2
  ns1 -->|"copie de zone (TSIG)"| ns2
```

## Résultats de la v1

| Test | Résultat |
|---|---|
| Résolution interne depuis ns1 et ns2 | Réussie, sans préciser de serveur |
| Copie de zone sans clé TSIG | Refusée |
| BIND arrêté sur ns1 | Les noms sont toujours trouvés |
| Délai pendant la panne | Environ 4 s par nom absent du cache |

![Bascule automatique](docs/images/08-bascule-automatique.png)

## Sécurité

- Aucune IP publique, SSH uniquement via IAP
- Compte quotidien en lecture seule, création via impersonation, aucune clé JSON
- Identité des VM sans aucun rôle IAM
- Récursion DNS réservée au réseau interne
- Clé TSIG jamais enregistrée dans le dépôt

## Coûts

- VM `e2-micro` arrêtées après chaque session
- Cloud NAT ouvert seulement pendant l'installation
- Budget avec alertes et [runbook de suppression](docs/runbooks/teardown.md)

## Versions

| Version | Contenu | État |
|---|---|---|
| [v1.0.0](https://github.com/DOFRADJO/gcp-hybrid-dns-platform/releases/tag/v1.0.0) | Installation manuelle | Terminée |
| v2 | Terraform | À venir |
| v3 | Ansible | À venir |
| v4 | GitHub Actions | À venir |
| v5 | Kubernetes | À venir |

## Reproduire la v1

1. [Prérequis : isolation et droits](docs/00-prerequisites.md)
2. [Installation manuelle](docs/01-manual-setup.md)
3. [Arrêt et suppression](docs/runbooks/teardown.md)

Les choix techniques sont expliqués dans [docs/decisions](docs/decisions).

## Limites connues

- Une seule région : une panne de `us-central1` arrête le service.
- La validation DNSSEC n'est pas activée dans BIND.
- `.dtambou` n'est pas une extension officielle : en production, utiliser un sous-domaine d'un domaine possédé.
