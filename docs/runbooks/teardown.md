# Runbook : arrêt et suppression

## But

Ne laisser aucune ressource facturée après une session ou une démo.

## 1. Fin de session (demo)

> Statut : testé le 2026-12-31.

```bash
gcloud compute instances stop ns1 --zone=us-central1-a
gcloud compute instances stop ns2 --zone=us-central1-b
gcloud compute routers nats delete dns-nat \
  --router=dns-router --region=us-central1 --quiet
```

## 2. Suppression des ressources (demo)

> Statut : à tester avec les VM. Action définitive.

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

## 3. Vérification (demo)

Chaque liste doit être vide :

```bash
for T in instances disks snapshots addresses routers firewall-rules networks; do
  echo "--- $T"
  gcloud compute $T list --format="value(name)"
done
echo "--- zones DNS"
gcloud dns managed-zones list --format="value(name)"
```

## 4. Suppression du projet (administrateur)

> Statut : à tester en fin de série. Méthode la plus sûre pour ne rien oublier.

```bash
gcloud projects describe PROJECT_ID --format="value(name,projectId)"
gcloud projects delete PROJECT_ID
```

- Relire l'ID avant de confirmer.
- Récupération possible pendant 30 jours : `gcloud projects undelete PROJECT_ID`.
- L'ID ne pourra pas être réutilisé.

## 5. Contrôle final (administrateur)

- [ ] Le projet n'apparaît plus dans `gcloud projects list`
- [ ] Billing > Reports : aucun nouveau coût après 48 h
- [ ] Budget de la démo supprimé
- [ ] Coût réel noté dans `docs/finops.md`

Conservés : organisation, dossier `demos`, utilisateur `demo`, dépôt GitHub.
