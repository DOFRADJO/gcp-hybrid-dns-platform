# Prérequis : isolation et moindre privilège

## But

Isoler la démo dans son propre projet et n'utiliser aucun compte administrateur au quotidien.

## Identités

| Identité | Rôle |
|---|---|
| Administrateur | Crée le projet et donne les droits |
| `demo@DOMAIN` | Compte quotidien, lecture seule |
| `deployer` | Crée le réseau, les VM et la zone DNS |
| `vm-dns` | Identité des serveurs DNS, sans aucun rôle |

## 1. Dossier et projet (administrateur)

Rôles nécessaires : `folderCreator` et `projectCreator`.

```bash
gcloud resource-manager folders create \
  --display-name="demos" --organization=ORG_ID
gcloud projects create PROJECT_ID \
  --name="dns-v1-manuel" --folder=FOLDER_ID
gcloud billing projects link PROJECT_ID --billing-account=BILLING_ID
gcloud config set project PROJECT_ID
```

## 2. API et comptes de service (administrateur)

```bash
gcloud services enable compute.googleapis.com iap.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com \
  oslogin.googleapis.com cloudresourcemanager.googleapis.com \
  dns.googleapis.com

gcloud iam service-accounts create deployer --display-name="Deployer"
gcloud iam service-accounts create vm-dns --display-name="VM DNS"
```

## 3. Droits (administrateur)

```bash
SA=PROJECT_ID.iam.gserviceaccount.com

for R in compute.networkAdmin compute.securityAdmin compute.instanceAdmin.v1 dns.admin; do
  gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:deployer@$SA" --role="roles/$R" --condition=None
done

gcloud iam service-accounts add-iam-policy-binding vm-dns@$SA \
  --member="serviceAccount:deployer@$SA" --role="roles/iam.serviceAccountUser"
gcloud iam service-accounts add-iam-policy-binding deployer@$SA \
  --member="user:demo@DOMAIN" --role="roles/iam.serviceAccountTokenCreator"
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:demo@DOMAIN" --role="roles/viewer" --condition=None
```

Aucune clé JSON n'est créée : `demo` agit à travers `deployer` (impersonation).

## 4. Vérification (demo)

```bash
gcloud config set project PROJECT_ID
gcloud config set auth/impersonate_service_account \
  deployer@PROJECT_ID.iam.gserviceaccount.com

gcloud compute networks list                   # autorisé
gcloud iam service-accounts create test-refus  # refusé
```

Refus attendu : `Permission 'iam.serviceAccounts.create' denied`.

## Dépannage

| Symptôme | Cause |
|---|---|
| `PERMISSION_DENIED` sur un projet | Il n'existe peut-être pas : vérifier avec `gcloud projects list` |
| La console demande un compte de facturation | Il est dans une autre organisation : ouvrir Billing depuis le projet |

## Nettoyage

`gcloud projects delete PROJECT_ID` supprime toutes les ressources de la démo.
