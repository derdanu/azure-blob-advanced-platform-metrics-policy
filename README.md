# Azure Policy: Advanced platform metrics for all Blob containers

`azurepolicy.json` is a custom Azure Policy definition in the Azure Policy Definitions REST body format. It configures the storage-account child `ContainerLevelCapacityMetrics` with `enabled: true` and `AllContainersFilter`, enabling **Container Blob Capacity** (`ContainerUsedSize`) and **Container Blob Count** (`ContainerBlobCount`) for all containers, including containers added later. It does not configure diagnostic settings or export metrics to Log Analytics.

The policy targets standard general-purpose v2 (`StorageV2`), standard legacy general-purpose v1 (`Storage`), standard legacy blob (`BlobStorage`), and premium block blob (`BlockBlobStorage`) accounts. It skips premium page blob and Azure Files-only accounts. An enabled rule with a list or prefix filter is noncompliant and remediation replaces that filter with all containers. An already-enabled all-containers rule is left alone.

## Register the definition at subscription scope

Run in the directory containing `azurepolicy.json` after signing in to Azure CLI and selecting the intended subscription:

```bash
subscription_id=$(az account show --query id -o tsv)
policy_id="/subscriptions/${subscription_id}/providers/Microsoft.Authorization/policyDefinitions/enable-blob-container-advanced-metrics"

# Read-only preflight: expect both aliases below to be listed.
az provider show --namespace Microsoft.Storage --expand 'resourceTypes/aliases' \
  --query "resourceTypes[?resourceType=='storageAccounts/advancedPlatformMetrics'].aliases[].name" -o tsv

# Create or update the custom definition. This does not assign it.
az rest --method put \
  --url "https://management.azure.com${policy_id}?api-version=2023-04-01" \
  --body @azurepolicy.json
```

Expected aliases: `Microsoft.Storage/storageAccounts/advancedPlatformMetrics/enabled` and `Microsoft.Storage/storageAccounts/advancedPlatformMetrics/ruleConfig.filterType`. If either alias is missing in your Azure cloud, stop and check provider support before registering the policy. For assignments across subscriptions, create the definition at their common management group instead.

## Pilot, enforce, and check

1. In **Azure Policy → Definitions**, open the new custom policy and assign it to a test resource group. Set **Effect** to `AuditIfNotExists` first. Review compliance and confirm that the accounts you expect to change are listed.
2. Change **Effect** to `DeployIfNotExists` and enable enforcement. Give the assignment a managed identity with **Storage Account Contributor** at the pilot resource-group scope. This is a built-in management-plane role that includes storage-account key access; keep its scope narrow. The portal can grant the required role if the assigning operator has role-assignment permission. When assigning through CLI/API, grant the identity's role separately.
3. For **existing** noncompliant accounts, start a remediation task from **Azure Policy → Remediation**. The policy also evaluates newly created and updated in-scope storage accounts. An ordinary compliance scan alone does not remediate existing resources.
4. Check a pilot account under **Storage account → Monitoring → Advanced platform metrics**. Confirm the rule is enabled and targets all containers. Then use **Metrics** to confirm both metrics are available and split by `ContainerName`. If data is missing, verify `Microsoft.Insights` is registered. Microsoft notes that metric changes can take up to six hours to appear.

**Cost and rollback:** Advanced platform metrics are billed. Estimate the impact and validate the pilot before expanding the assignment. Disabling or removing the assignment stops future policy enforcement; it does not turn off rules already deployed. To roll back, first stop enforcement, then disable or restore the previous filter on affected accounts as appropriate.

References: [Blob Storage advanced platform metrics](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-storage-advanced-platform-metrics) · [Child-resource schema](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2026-04-01/storageaccounts/advancedplatformmetrics) · [DeployIfNotExists](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deploy-if-not-exists) · [Azure Policy tutorial](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/create-and-manage)
