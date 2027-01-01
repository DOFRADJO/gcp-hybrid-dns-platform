# Prérequis : isolation et moindre privilège

## But

Isoler la démo dans son propre projet et n'utiliser aucun compte administrateur au quotidien.

## Qui fait quoi

| Identité | Rôle |
|---|---|
| 🔴 **Administrateur** | Crée le projet et donne les droits |
| 🟢 **demo** | Compte quotidien, lecture seule |
| `deployer` | Crée le réseau, les VM et la zone DNS |
| `vm-dns` | Identité des serveurs DNS, sans aucun rôle |

Chaque étape indique le compte à utiliser. Ouvrir Cloud Shell avec chaque compte dans un profil de navigateur différent.

## 1. 🔴 Remplir les valeurs (administrateur)

**C'est le seul endroit à modifier.** Les autres commandes se copient sans changement.

Trouver les identifiants :

```bash
gcloud organizations list
gcloud billing accounts list
```

Remplacer les quatre valeurs `A_REMPLIR`, puis lancer :

```bash
cat > ~/dns-admin.env << 'VALUES'
export ORG_ID="A_REMPLIR"
export BILLING_ID="A_REMPLIR"
export DEMO_USER="A_REMPLIR"   # demo@example.com
export PROJECT_ID="A_REMPLIR"  # unique in the world, 6 to 30 characters
VALUES

source ~/dns-admin.env
```

## 2. 🔴 Créer le dossier et le projet (administrateur)

Rôles nécessaires sur l'organisation : `folderCreator` et `projectCreator`.

Si le dossier `demos` existe déjà, sauter cette commande :

```bash
gcloud resource-manager folders create \
  --display-name="demos" --organization=$ORG_ID
```

```bash
FOLDER_ID=$(gcloud resource-manager folders list \
  --organization=$ORG_ID --filter="displayName=demos" \
  --format="value(name)" | sed 's|folders/||')

gcloud projects create $PROJECT_ID --name="dns-v1-manuel" --folder=$FOLDER_ID
gcloud billing projects link $PROJECT_ID --billing-account=$BILLING_ID
gcloud config set project $PROJECT_ID
```

Vérification : `billingEnabled: true` s'affiche.

## 3. 🔴 Créer le budget (administrateur)

Le montant est dans la devise du compte de facturation. Le budget alerte, mais ne bloque pas les dépenses.

```bash
gcloud services enable billingbudgets.googleapis.com

gcloud billing budgets create --billing-account=$BILLING_ID \
  --display-name="budget-$PROJECT_ID" --budget-amount=10 \
  --filter-projects="projects/$PROJECT_ID" \
  --credit-types-treatment=exclude-all-credits \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0
```

## 4. 🔴 Créer les comptes de service et donner les droits (administrateur)

```bash
SA=$PROJECT_ID.iam.gserviceaccount.com

gcloud services enable compute.googleapis.com iap.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com \
  oslogin.googleapis.com cloudresourcemanager.googleapis.com \
  dns.googleapis.com

gcloud iam service-accounts create deployer --display-name="Deployer"
gcloud iam service-accounts create vm-dns --display-name="VM DNS"

# New service accounts are not visible everywhere immediately
sleep 20

for R in compute.networkAdmin compute.securityAdmin compute.instanceAdmin.v1 dns.admin; do
  gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:deployer@$SA" --role="roles/$R" --condition=None > /dev/null
done

# deployer can attach vm-dns to the VMs
gcloud iam service-accounts add-iam-policy-binding vm-dns@$SA \
  --member="serviceAccount:deployer@$SA" --role="roles/iam.serviceAccountUser" > /dev/null

# demo acts through deployer: no JSON key is ever created
gcloud iam service-accounts add-iam-policy-binding deployer@$SA \
  --member="user:$DEMO_USER" --role="roles/iam.serviceAccountTokenCreator" > /dev/null
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="user:$DEMO_USER" --role="roles/viewer" --condition=None > /dev/null
```

Vérification : 4 rôles pour `deployer`, 1 pour `demo`.

```bash
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:(deployer@ $DEMO_USER)" \
  --format="value(bindings.members,bindings.role)"
```

## 5. 🟢 Préparer la session (demo)

Changer de compte. Remplacer `A_REMPLIR` par le même `PROJECT_ID` :

```bash
cat > ~/dns.sh << 'VALUES'
export PROJECT_ID="A_REMPLIR"
export REGION=us-central1
export VMDNS=vm-dns@$PROJECT_ID.iam.gserviceaccount.com
gcloud config set project $PROJECT_ID
gcloud config set auth/impersonate_service_account \
  deployer@$PROJECT_ID.iam.gserviceaccount.com
VALUES

source ~/dns.sh
```

Au début de chaque session, lancer `source ~/dns.sh`.

## 6. 🟢 Vérifier le moindre privilège (demo)

```bash
gcloud compute networks list                   # autorisé
gcloud iam service-accounts create test-refus  # refusé
```

Le refus attendu est `Permission 'iam.serviceAccounts.create' denied`.

Suite : [installation manuelle](01-manual-setup.md).

## Dépannage

| Symptôme | Cause |
|---|---|
| `INVALID_ARGUMENT` ou `Unknown service account` | Une valeur `A_REMPLIR` n'a pas été remplacée, ou le fichier de variables n'est pas chargé |
| `PERMISSION_DENIED` sur un projet | Il n'existe peut-être pas : vérifier avec `gcloud projects list` |
| Erreur `getAccessToken` avec demo | Les droits ne sont pas encore actifs : attendre 2 à 5 minutes |
| La console demande un compte de facturation | Il est dans une autre organisation : ouvrir Billing depuis le projet |

## Nettoyage

Voir le [runbook de suppression](runbooks/teardown.md).
