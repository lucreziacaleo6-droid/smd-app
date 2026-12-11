# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard



## Azure

The commands below use the environment variables defined in `~/smd/azure.sh` (`LOCATION`, `RG`, `SQL_SERVER`, `DB_PASSWORD_FILE`, `ACR`, `GH_REPO`), loaded with `source ~/smd/azure.sh`.

### Live Application
- **Web URL:** https://ledger-web.yellowforest-6da6b131.francecentral.azurecontainerapps.io
- **API URL:** https://ledger-api.yellowforest-6da6b131.francecentral.azurecontainerapps.io

### Deployment Commands

#### 1. Register resource providers
```bash
for p in Microsoft.ContainerRegistry Microsoft.App Microsoft.OperationalInsights Microsoft.Sql Microsoft.ManagedIdentity; do
  az provider register --namespace "$p"
done

### 2. Live Application
- **Web URL:** https://ledger-web.yellowforest-6da6b131.francecentral.azurecontainerapps.io
- **API URL:** https://ledger-api.yellowforest-6da6b131.francecentral.azurecontainerapps.io

### 3. Deployment Commands

Set the environment variables (storing the database password in `$DB_PASSWORD_FILE` and never committing it):

```bash
RG="rg-ledger"
LOCATION="francecentral"
SQL_SERVER="ledger-sql-<your-handle>"
DB_PASSWORD_FILE="$HOME/smd/db-password.txt"
ACR="acrledger<your-handle>"
GH_REPO="<your-github-owner>/smd-app"


## Author

<lucreziacaleo-sys>
