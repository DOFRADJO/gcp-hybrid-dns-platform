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

## Machines virtuelles

Deux zones pour survivre à une panne de zone, aucune IP publique.

```bash
VMDNS=vm-dns@PROJECT_ID.iam.gserviceaccount.com

create_dns_vm() {
  gcloud compute instances create "$1" --zone="$2" --private-network-ip="$3" \
    --machine-type=e2-micro --subnet=dns-subnet --no-address \
    --image-family=debian-13 --image-project=debian-cloud \
    --boot-disk-type=pd-standard --boot-disk-size=10GB \
    --service-account=$VMDNS --no-scopes \
    --metadata=enable-oslogin=TRUE \
    --shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring \
    --labels=app=dns,env=demo,version=v1
}

create_dns_vm ns1 us-central1-a 10.10.0.10
create_dns_vm ns2 us-central1-b 10.10.0.11
```

![VM sans IP publique](images/06-vm-sans-ip-publique.png)

## Accès SSH (administrateur)

`demo` n'accède qu'à ns1 et ns2, sur le port 22, via IAP.

```bash
DEMO=user:demo@DOMAIN

cat > /tmp/iap-condition.yaml << 'YAML'
title: ssh-dns-vms-only
expression: (destination.ip == "10.10.0.10" || destination.ip == "10.10.0.11") && destination.port == 22
YAML

gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=$DEMO --role=roles/iap.tunnelResourceAccessor \
  --condition-from-file=/tmp/iap-condition.yaml
gcloud compute instances add-iam-policy-binding ns1 \
  --zone=us-central1-a --member=$DEMO --role=roles/compute.osAdminLogin
gcloud compute instances add-iam-policy-binding ns2 \
  --zone=us-central1-b --member=$DEMO --role=roles/compute.osAdminLogin
gcloud iam service-accounts add-iam-policy-binding $VMDNS \
  --member=$DEMO --role=roles/iam.serviceAccountUser
```

## Installation de BIND

Les VM n'ont pas d'accès à Internet. Cloud NAT est ouvert seulement pendant l'installation.

```bash
gcloud compute routers create dns-router --network=dns-vpc --region=us-central1
gcloud compute routers nats create dns-nat \
  --router=dns-router --region=us-central1 \
  --auto-allocate-nat-external-ips --nat-custom-subnet-ip-ranges=dns-subnet
```

Le SSH se fait avec l'identité `demo`, sans impersonation :

```bash
gcloud config unset auth/impersonate_service_account

s1() { gcloud compute ssh ns1 --zone=us-central1-a --tunnel-through-iap --command="$1"; }
s2() { gcloud compute ssh ns2 --zone=us-central1-b --tunnel-through-iap --command="$1"; }

INSTALL='sudo apt-get update -q &&
  sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -yq &&
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -yq bind9 bind9-utils bind9-dnsutils'
s1 "$INSTALL"
s2 "$INSTALL"
```

Supprimer ensuite le NAT : voir [le runbook](runbooks/teardown.md).

## Configuration

Les fichiers se trouvent dans [`manual/ns1`](../manual/ns1) et [`manual/ns2`](../manual/ns2). Les copier dans `/etc/bind/` sur chaque serveur.

La clé TSIG est créée sur ns1 puis envoyée à ns2, sans être affichée :

```bash
s1 'sudo sh -c "umask 077; tsig-keygen -a hmac-sha256 transfer-key > /etc/bind/transfer.key"'
s1 'sudo cat /etc/bind/transfer.key' | s2 'sudo sh -c "umask 077; cat > /etc/bind/transfer.key"'
s1 'sudo chown root:bind /etc/bind/transfer.key && sudo chmod 640 /etc/bind/transfer.key'
s2 'sudo chown root:bind /etc/bind/transfer.key && sudo chmod 640 /etc/bind/transfer.key'
```

Redémarrer ns1, puis ns2 :

```bash
s1 'sudo named-checkconf -z && sudo systemctl restart named'
s2 'sudo named-checkconf && sudo systemctl restart named'
```

## Vérification

### ns1 répond pour le réseau interne et pour Internet

![Résolution sur ns1](images/03-dig-ns1.png)

### ns2 a copié la zone, et la copie sans clé est refusée

![Transfert TSIG](images/04-transfert-tsig.png)

### Test de panne

BIND est arrêté sur ns1 :

```bash
s1 'sudo systemctl stop named'
s2 'dig @10.10.0.10 printer.office.dtambou +short +time=2 +tries=1'
s2 'dig @10.10.0.11 printer.office.dtambou +short'
s1 'sudo systemctl start named'
```

![Test de panne](images/05-test-panne.png)

1. ns1 est coupé : connexion refusée.
2. ns2 répond toujours pour le réseau interne.
3. ns2 résout aussi les noms d'Internet.

Ici, ns2 est interrogé directement. La bascule des clients est testée plus bas.

## Cloud DNS : utiliser ns1 et ns2 dans tout le réseau

Par défaut, les VM interrogent le DNS de GCP, qui ne connaît pas `office.dtambou`. Une zone de transfert lui indique d'interroger ns1 et ns2.

```bash
gcloud compute firewall-rules create allow-cloud-dns \
  --network=dns-vpc --direction=INGRESS --allow=tcp:53,udp:53 \
  --source-ranges=35.199.192.0/19 \
  --target-service-accounts=$VMDNS

gcloud dns managed-zones create office-dtambou \
  --description="Forward office.dtambou to ns1 and ns2" \
  --dns-name="office.dtambou." --visibility=private \
  --networks=dns-vpc --forwarding-targets=10.10.0.10,10.10.0.11 \
  --labels=app=dns,env=demo,version=v1
```

Les noms internes sont maintenant trouvés sans préciser de serveur :

![Résolution via Cloud DNS](images/07-cloud-dns-sans-arobase.png)

## Bascule automatique

BIND est arrêté sur ns1. Les noms demandés sont nouveaux, pour éviter une réponse en cache.

```bash
s2 'sudo rndc querylog on'
s1 'sudo systemctl stop named'
s1 'for N in ns1 ns2; do dig $N.office.dtambou +noall +answer +stats | grep -E "IN|Query time"; done'
s2 'sudo journalctl -u named --since "-5 min" --no-pager | grep "query:" | grep "35.199"'
s1 'sudo systemctl start named'
s2 'sudo rndc querylog off'
```

![Bascule automatique](images/08-bascule-automatique.png)

- Les réponses arrivent malgré la panne de ns1.
- Les journaux montrent que Cloud DNS interroge ns2.

**Limite mesurée :** environ 4 secondes par nom absent du cache pendant la panne.

## Dépannage

| Symptôme | Cause et solution |
|---|---|
| `dig printer.office.dtambou` ne renvoie rien | La zone de transfert Cloud DNS n'existe pas encore : la créer, ou ajouter `@10.10.0.10` |
| ns2 ne voit pas une modification | Le numéro de série n'a pas été augmenté sur ns1 |
| SSH refusé | Retirer l'impersonation : le droit est donné à `demo` |
