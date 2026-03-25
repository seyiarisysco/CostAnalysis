# Cloud Cost Export — Azure Function

Automated weekly export of billing data from **AWS**, **Azure**, and **GCP**,
enriched with TLT / Organization Owner from SRMD, delivered as a CSV to a
SharePoint Document Library.

---

## Output CSV columns

| Column | Source |
|---|---|
| Account ID | Cloud provider account/subscription/project ID |
| Account Name | Display name from the cloud provider |
| Cloud | AWS / Azure / GCP |
| Total Spend (Unblended) USD | Unblended cost for the previous week |
| RI Savings USD | Reserved Instance savings (AWS & Azure) |
| Savings Plan Savings USD | Savings Plans (AWS) / CUD (GCP) savings |
| TLT / Organization Owner | Mapped from SRMD CSV |

---

## Architecture

```
[AWS Cost Explorer]  ─┐
[Azure Cost Mgmt]    ─┤──► Azure Function (weekly timer) ──► CSV ──► SharePoint
[GCP BigQuery export]─┘         ▲
                                 │
                    [SRMD CSV in Azure Blob Storage]
```

**Trigger:** Every Monday at 06:00 UTC  
**Billing window:** Previous Monday → Sunday (7 days)

---

## Prerequisites

### 1. AWS

- An IAM user or role with these read-only policies:
  - `ce:GetCostAndUsage`
  - `ce:GetReservationUtilization`
  - `ce:GetSavingsPlansUtilization`
- For multi-account orgs, the principal must be in the **management account**
  or have `organizations:ListAccounts` + a trust policy on each linked account.

### 2. Azure

Create an **App Registration** in Azure AD, then grant it these roles:

| Scope | Role |
|---|---|
| Management group (all subscriptions) | Cost Management Reader |
| Management group | Reader |
| SharePoint site (via Graph API) | Sites.ReadWrite.All |

```bash
# Create app registration
az ad app create --display-name "cloud-cost-export"

# Assign cost reader at management group level
az role assignment create \
  --assignee <client-id> \
  --role "Cost Management Reader" \
  --scope "/providers/Microsoft.Management/managementGroups/<mg-id>"
```

### 3. GCP

- Enable the **Cloud Billing export to BigQuery** in the GCP console.
- Grant the service account **BigQuery Data Viewer** on the export dataset.
- The function uses Application Default Credentials when running on Azure
  (pass `GCP_SERVICE_ACCOUNT_JSON` env var with the key file contents).

### 4. SRMD CSV format

The file must be named `srmd_mapping.csv` (configurable) and have at least:

```csv
account_id,tlt
123456789012,Sysco Technology - HCET
/subscriptions/aaaa-bbbb,Sysco Finance - Treasury
my-gcp-project,Sysco Operations - Supply Chain
```

Upload this file to the Azure Blob container before the Monday trigger.

### 5. SharePoint

To find the Site ID and Drive ID:

```bash
# Get site ID
curl -H "Authorization: Bearer <token>" \
  "https://graph.microsoft.com/v1.0/sites/<hostname>:/sites/<site-name>"

# Get drive ID (Document Libraries)
curl -H "Authorization: Bearer <token>" \
  "https://graph.microsoft.com/v1.0/sites/<site-id>/drives"
```

---

## Local development

### Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Test with synthetic data (no credentials needed)

```bash
python run_local.py \
  --srmd sample_srmd_mapping.csv \
  --dry-run
```

### Test with real credentials

```bash
# Set env vars or copy local.settings.json and load with python-dotenv
python run_local.py \
  --srmd /path/to/srmd_mapping.csv \
  --clouds aws azure gcp
```

Output CSV is written to `./output/cloud_cost_export_<year>-W<week>.csv`.

---

## Azure Function deployment

### Option A — Azure CLI

```bash
# Create Function App (Python 3.11, Consumption plan)
az functionapp create \
  --resource-group <rg> \
  --consumption-plan-location eastus \
  --runtime python \
  --runtime-version 3.11 \
  --functions-version 4 \
  --name cloud-cost-export \
  --storage-account <storage-account>

# Deploy
func azure functionapp publish cloud-cost-export

# Set all environment variables (repeat for each)
az functionapp config appsettings set \
  --name cloud-cost-export \
  --resource-group <rg> \
  --settings \
    AWS_ACCESS_KEY_ID="..." \
    AWS_SECRET_ACCESS_KEY="..." \
    AZURE_TENANT_ID="..." \
    AZURE_CLIENT_ID="..." \
    AZURE_CLIENT_SECRET="..." \
    GCP_BILLING_PROJECT_ID="..." \
    GCP_SERVICE_ACCOUNT_JSON="..." \
    SRMD_BLOB_CONNECTION_STRING="..." \
    SHAREPOINT_SITE_ID="..." \
    SHAREPOINT_DRIVE_ID="..." \
    SHAREPOINT_FOLDER_PATH="Cloud Cost Reports/Weekly"
```

### Option B — Store secrets in Azure Key Vault (recommended for production)

```bash
# Store a secret
az keyvault secret set \
  --vault-name <vault> \
  --name "AWS-SECRET-ACCESS-KEY" \
  --value "<secret>"

# Reference in Function App settings (no secret value in config)
az functionapp config appsettings set \
  --name cloud-cost-export \
  --resource-group <rg> \
  --settings \
    "AWS_SECRET_ACCESS_KEY=@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/AWS-SECRET-ACCESS-KEY/)"
```

---

## Weekly operations checklist

Before Monday 06:00 UTC each week:

1. Export the SRMD account→TLT mapping CSV from the SRMD portal.
2. Upload the file to the Azure Blob container as `srmd_mapping.csv`
   (it overwrites the previous week's file).
3. The function fires automatically at 06:00 UTC and delivers
   `cloud_cost_export_<YYYY>-W<WW>.csv` to the SharePoint folder.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `TLT / Organization Owner` = "Unassigned" for some rows | Account ID not in SRMD CSV — add mapping and re-upload |
| AWS 403 error | IAM role lacks billing read permissions |
| Azure 401 error | App registration secret expired — rotate in Azure AD |
| GCP BigQuery not found | Billing export not enabled, or wrong dataset/table env vars |
| SharePoint upload 403 | Graph API app lacks `Sites.ReadWrite.All` |
| Function timeout | Increase `functionTimeout` in `host.json` (max 10 min on Consumption plan) |
