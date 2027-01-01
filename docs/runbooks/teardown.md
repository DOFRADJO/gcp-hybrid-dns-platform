# Runbook : arrêt et suppression

## But

Ne laisser aucune ressource facturée après une session ou une démo.

| Situation | Section |
|---|---|
| Je reprends plus tard | 1. Arrêter |
| J'ai fini la démo | 2. Supprimer, puis 3. Vérifier |
| Je n'ai plus besoin du projet | 4. Supprimer le projet |

Avant toute commande, charger le mode création et vérifier le projet affiché :

```bash
source ~/dns.sh
gcloud config get-value project
```

## 1. 🟢 Arrêter en fin de session (demo)

> Testé le 2026-12-31.

```bash
gcloud compute instances stop ns1 --zone=us-central1-a
gcloud compute instances stop ns2 --zone=us-central1-b
```

Si Cloud NAT est encore ouvert :

```bash
gcloud compute routers nats delete dns-nat \
  --router=dns-router --region=us-central1 --quiet
```

`NAT not found` signifie qu'il est déjà supprimé. Les disques restent facturés, hors offre gratuite.

## 2. 🟢 Supprimer les ressources (demo)

> Testé le 2027-01-01. **Action définitive.**

L'ordre compte : une ressource utilisée ne peut pas être supprimée.

```bash
gcloud dns managed-zones delete office-dtambou --quiet
gcloud compute instances delete ns1 --zone=us-central1-a --quiet
gcloud compute instances delete ns2 --zone=us-central1-b --quiet
gcloud compute routers delete dns-router --region=us-central1 --quiet
gcloud compute firewall-rules delete \
  allow-iap-ssh allow-dns-internal allow-cloud-dns --quiet
gcloud compute networks subnets delete dns-subnet --region=us-central1 --quiet
gcloud compute networks delete dns-vpc --quiet
```

## 3. 🟢 Vérifier (demo)

> Testé le 2027-01-01.

Rien ne doit s'afficher sous les titres. Les avertissements d'impersonation sont normaux.

```bash
for T in instances disks snapshots addresses routers firewall-rules networks; do
  echo "--- $T"
  gcloud compute $T list --format="value(name)"
done
echo "--- zones DNS"
gcloud dns managed-zones list --format="value(name)"
```

## 4. 🔴 Supprimer le projet (administrateur)

> Testé le 2027-01-01. **Tout le contenu du projet disparaît.**

```bash
source ~/dns-admin.env
gcloud projects describe $PROJECT_ID --format="value(name,projectId)"
```

Si le nom et l'ID sont exactement ceux attendus :

```bash
gcloud projects delete $PROJECT_ID
```

- Relire l'ID entre crochets avant de répondre `Y`. Au moindre doute, répondre `n`.
- Récupération possible pendant 30 jours avec `gcloud projects undelete`.
- L'ID ne pourra pas être réutilisé.

## 5. 🔴 Contrôle final (administrateur)

- [ ] `gcloud projects describe $PROJECT_ID` affiche `DELETE_REQUESTED`
- [ ] Billing > Reports : aucun nouveau coût après 48 h
- [ ] Budget de la démo supprimé
- [ ] Coût réel noté dans `docs/finops.md`

## Dépannage

| Symptôme | Solution |
|---|---|
| `403 ... instances.stop` ou `instances.delete` | Mode SSH encore actif : lancer `source ~/dns.sh` |
| `Cannot delete an inactive project` | La suppression est déjà demandée. La liste des projets peut avoir du retard |
