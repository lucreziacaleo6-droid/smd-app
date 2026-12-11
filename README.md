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

The commands below use the environment variables defined in `~/smd/azure.sh` (`LOCATION`, `RG`, `ACR`, `GH_REPO`), loaded with `source ~/smd/azure.sh`.

### 1. Register resource providers

```bash
for p in Microsoft.ContainerRegistry Microsoft.App Microsoft.OperationalInsights Microsoft.Sql Microsoft.ManagedIdentity; do
  az provider register --namespace "$p"
done



## Author

<lucreziacaleo-sys>
