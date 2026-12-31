# v1 : installation manuelle

## Pare-feu avant (réseau default)

| Règle | Source | Autorise |
|---|---|---|
| default-allow-icmp | 0.0.0.0/0 | icmp |
| default-allow-internal | 10.128.0.0/9 | tcp, udp (tous les ports), icmp |
| default-allow-rdp | 0.0.0.0/0 | tcp:3389 |
| default-allow-ssh | 0.0.0.0/0 | tcp:22 |

Trois règles sur quatre sont ouvertes à tout Internet : réseau supprimé.
