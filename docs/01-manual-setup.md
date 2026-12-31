# v1 : installation manuelle

## Pare-feu avant (réseau default)

| Règle | Source | Autorise |
|---|---|---|
| default-allow-icmp | 0.0.0.0/0 | icmp |
| default-allow-internal | 10.128.0.0/9 | tcp, udp (tous les ports), icmp |
| default-allow-rdp | 0.0.0.0/0 | tcp:3389 |
| default-allow-ssh | 0.0.0.0/0 | tcp:22 |

Trois règles sur quatre sont ouvertes à tout Internet : réseau supprimé.

![Pare-feu avant](images/01-firewall-avant.png)

## Suppression du réseau default

> Action définitive. Vérifier d'abord qu'aucune ressource n'utilise ce réseau.

Les règles de pare-feu doivent être supprimées avant le réseau.

```bash
gcloud compute firewall-rules delete \
  default-allow-icmp default-allow-internal \
  default-allow-rdp default-allow-ssh --quiet

gcloud compute networks delete default --quiet
```

Vérification : `gcloud compute networks list` ne doit plus afficher `default`.

## Réseau

```bash
gcloud compute networks create dns-vpc --subnet-mode=custom
gcloud compute networks subnets create dns-subnet \
  --network=dns-vpc --region=us-central1 --range=10.10.0.0/24
```

## Pare-feu après

| Règle | Source | Autorise | Cible |
|---|---|---|---|
| allow-iap-ssh | 35.235.240.0/20 (IAP) | tcp:22 | vm-dns |
| allow-dns-internal | 10.10.0.0/24 | tcp:53, udp:53 | vm-dns |

![Pare-feu après](images/02-firewall-apres.png)
