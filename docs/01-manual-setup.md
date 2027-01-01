# v1 : installation manuelle

## But

Construire deux serveurs DNS redondants pour `office.dtambou`, utilisables par tout le réseau.

Avant de commencer : [prérequis](00-prerequisites.md). Les commandes se copient sans modification.

## Comptes et modes

| Repère | Compte | Commande à lancer avant |
|---|---|---|
| 🔴 | Administrateur | `source ~/dns-admin.env` |
| 🟢 Création | demo, via `deployer` | `source ~/dns.sh` |
| 🔵 SSH | demo, en son nom | `source ~/dns-ssh.sh` |

Créer une fois le fichier du mode SSH, avec demo :

```bash
cat > ~/dns-ssh.sh << 'VALUES'
# SSH access is granted to demo itself, so impersonation is turned off
gcloud config unset auth/impersonate_service_account
s1() { gcloud compute ssh ns1 --zone=us-central1-a --tunnel-through-iap --command="$1"; }
s2() { gcloud compute ssh ns2 --zone=us-central1-b --tunnel-through-iap --command="$1"; }
VALUES
```

## 1. 🟢 Supprimer le réseau default

Trois de ses quatre règles sont ouvertes à tout Internet :

![Pare-feu avant](images/01-firewall-avant.png)

> Action définitive. À faire seulement dans un projet neuf.

```bash
source ~/dns.sh

gcloud compute firewall-rules delete \
  default-allow-icmp default-allow-internal \
  default-allow-rdp default-allow-ssh --quiet
gcloud compute networks delete default --quiet
```

## 2. 🟢 Créer le réseau

```bash
gcloud compute networks create dns-vpc --subnet-mode=custom
gcloud compute networks subnets create dns-subnet \
  --network=dns-vpc --region=$REGION --range=10.10.0.0/24
```

## 3. 🟢 Ouvrir le minimum dans le pare-feu

Les règles ne visent que les VM qui portent l'identité `vm-dns`.

```bash
# SSH through IAP only
gcloud compute firewall-rules create allow-iap-ssh \
  --network=dns-vpc --allow=tcp:22 \
  --source-ranges=35.235.240.0/20 --target-service-accounts=$VMDNS

# DNS from the subnet (TCP is needed for zone transfers)
gcloud compute firewall-rules create allow-dns-internal \
  --network=dns-vpc --allow=tcp:53,udp:53 \
  --source-ranges=10.10.0.0/24 --target-service-accounts=$VMDNS

# DNS from Cloud DNS forwarding
gcloud compute firewall-rules create allow-cloud-dns \
  --network=dns-vpc --allow=tcp:53,udp:53 \
  --source-ranges=35.199.192.0/19 --target-service-accounts=$VMDNS
```

![Pare-feu après](images/02-firewall-apres.png)

## 4. 🟢 Créer les deux VM

Deux zones pour survivre à une panne de zone, aucune IP publique.

```bash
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

## 5. 🔴 Autoriser le SSH (administrateur)

`demo` n'accède qu'à ns1 et ns2, sur le port 22, via IAP.

```bash
source ~/dns-admin.env
gcloud config set project $PROJECT_ID

cat > /tmp/iap-condition.yaml << 'YAML'
title: ssh-dns-vms-only
expression: (destination.ip == "10.10.0.10" || destination.ip == "10.10.0.11") && destination.port == 22
YAML

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="user:$DEMO_USER" --role=roles/iap.tunnelResourceAccessor \
  --condition-from-file=/tmp/iap-condition.yaml > /dev/null
gcloud compute instances add-iam-policy-binding ns1 \
  --zone=us-central1-a --member="user:$DEMO_USER" --role=roles/compute.osAdminLogin
gcloud compute instances add-iam-policy-binding ns2 \
  --zone=us-central1-b --member="user:$DEMO_USER" --role=roles/compute.osAdminLogin
gcloud iam service-accounts add-iam-policy-binding \
  vm-dns@$PROJECT_ID.iam.gserviceaccount.com \
  --member="user:$DEMO_USER" --role=roles/iam.serviceAccountUser
```

Attendre 2 minutes. L'administrateur n'est plus nécessaire ensuite.

## 6. 🔵 Vérifier le SSH

```bash
source ~/dns-ssh.sh
s1 'hostname; sudo whoami; curl -m 5 https://deb.debian.org'
s2 'hostname; sudo whoami'
```

Attendu : `ns1`, `root`, puis un **échec** de `curl`. La VM n'a pas d'accès à Internet.

## 7. Installer BIND

🟢 Ouvrir une sortie temporaire avec Cloud NAT :

```bash
source ~/dns.sh
gcloud compute routers create dns-router --network=dns-vpc --region=$REGION
gcloud compute routers nats create dns-nat \
  --router=dns-router --region=$REGION \
  --auto-allocate-nat-external-ips --nat-custom-subnet-ip-ranges=dns-subnet
sleep 60
```

🔵 Installer sur les deux VM :

```bash
source ~/dns-ssh.sh
INSTALL='sudo apt-get update -q &&
  sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -yq &&
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -yq bind9 bind9-utils bind9-dnsutils'
s1 "$INSTALL"
s2 "$INSTALL"

s1 'systemctl is-active named'
s2 'systemctl is-active named'
```

🟢 Si les deux affichent `active`, refermer la sortie, car elle est facturée :

```bash
source ~/dns.sh
gcloud compute routers nats delete dns-nat \
  --router=dns-router --region=$REGION --quiet
```

## 8. 🔵 Configurer BIND

Les fichiers commentés se trouvent dans [`manual/ns1`](../manual/ns1) et [`manual/ns2`](../manual/ns2).

`git clone` s'exécute dans Cloud Shell, qui a accès à Internet. Les VM n'en ont pas : elles reçoivent les fichiers par SSH.

```bash
source ~/dns-ssh.sh
git clone https://github.com/DOFRADJO/gcp-hybrid-dns-platform.git ~/gcp-hybrid-dns-platform
cd ~/gcp-hybrid-dns-platform/manual

for F in named.conf.options named.conf.local db.office.dtambou; do
  s1 "sudo tee /etc/bind/$F > /dev/null" < ns1/$F
done
for F in named.conf.options named.conf.local; do
  s2 "sudo tee /etc/bind/$F > /dev/null" < ns2/$F
done
```

ns2 ne reçoit pas `db.office.dtambou` : il copiera la zone depuis ns1.

Créer la clé TSIG sur ns1 et l'envoyer à ns2, sans l'afficher :

```bash
s1 'sudo sh -c "umask 077; tsig-keygen -a hmac-sha256 transfer-key > /etc/bind/transfer.key"'
s1 'sudo cat /etc/bind/transfer.key' | s2 'sudo sh -c "umask 077; cat > /etc/bind/transfer.key"'
s1 'sudo chown root:bind /etc/bind/transfer.key && sudo chmod 640 /etc/bind/transfer.key'
s2 'sudo chown root:bind /etc/bind/transfer.key && sudo chmod 640 /etc/bind/transfer.key'
```

Redémarrer ns1, puis ns2 :

```bash
s1 'sudo named-checkconf -z && sudo systemctl restart named && systemctl is-active named'
s2 'sudo named-checkconf && sudo systemctl restart named && systemctl is-active named'
```

## 9. 🔵 Vérifier les deux serveurs

```bash
source ~/dns-ssh.sh
s1 'dig @127.0.0.1 printer.office.dtambou +short; dig @127.0.0.1 google.com +short'
s2 'dig @10.10.0.11 printer.office.dtambou +short'
s2 'dig @10.10.0.10 office.dtambou AXFR'
```

Attendu : `10.10.0.50`, des IP publiques, `10.10.0.50`, puis `Transfer failed` car la clé n'est pas fournie.

![Résolution sur ns1](images/03-dig-ns1.png)

![Transfert TSIG](images/04-transfert-tsig.png)

## 10. 🔵 Tester la panne

```bash
source ~/dns-ssh.sh
s1 'sudo systemctl stop named'
s2 'dig @10.10.0.10 printer.office.dtambou +short +time=2 +tries=1'
s2 'dig @10.10.0.11 printer.office.dtambou +short'
s1 'sudo systemctl start named'
```

Attendu : `connection refused` pour ns1, `10.10.0.50` pour ns2.

![Test de panne](images/05-test-panne.png)

## 11. 🟢 Utiliser ns1 et ns2 dans tout le réseau

Par défaut, les VM interrogent le DNS de GCP, qui ne connaît pas `office.dtambou`. Une zone de transfert lui indique d'interroger ns1 et ns2.

```bash
source ~/dns.sh
gcloud dns managed-zones create office-dtambou \
  --description="Forward office.dtambou to ns1 and ns2" \
  --dns-name="office.dtambou." --visibility=private \
  --networks=dns-vpc --forwarding-targets=10.10.0.10,10.10.0.11 \
  --labels=app=dns,env=demo,version=v1
sleep 60
```

🔵 Vérifier, sans préciser de serveur :

```bash
source ~/dns-ssh.sh
s1 'dig printer.office.dtambou +short'
s2 'dig printer.office.dtambou +short'
```

![Résolution via Cloud DNS](images/07-cloud-dns-sans-arobase.png)

## 12. 🔵 Tester la bascule automatique

Les noms demandés sont nouveaux, pour éviter une réponse en cache.

```bash
source ~/dns-ssh.sh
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

**Limite mesurée :** environ 4 secondes par nom absent du cache pendant la panne (4 mesures, sur deux déploiements).

## Dépannage

| Symptôme | Cause et solution |
|---|---|
| SSH refusé, `4033: not authorized` | Lancer `source ~/dns-ssh.sh` : le droit est donné à demo, pas à `deployer` |
| Création refusée | Lancer `source ~/dns.sh` : seul `deployer` peut créer |
| `disk size of under [200GB]` | Sans conséquence : un serveur DNS utilise très peu le disque |
| `s1: command not found` | Nouvelle session : relancer `source ~/dns-ssh.sh` |
| `dig printer.office.dtambou` ne renvoie rien | La zone Cloud DNS (étape 11) n'existe pas encore |
| ns2 ne voit pas une modification | Le numéro de série n'a pas été augmenté sur ns1 |

## Nettoyage

Après chaque session et en fin de démo : [runbook](runbooks/teardown.md).
