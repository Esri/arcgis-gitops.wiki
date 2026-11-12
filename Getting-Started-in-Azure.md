This walkthrough will guide you through using GitHub Actions to provision core resources for an ArcGIS Enterprise in Microsoft Azure public cloud.

In particular, the walkthrough will:

1. Create a private GitHub repository
2. Create an Azure Blob Container for Terraform backend
3. Configure the private GitHub repository settings
4. Provision core Azure resources for the ArcGIS Enterprise

The walkthrough uses [azure/arcgis-enterprise-core](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-enterprise-core) template.

Duration: about 30 minutes

## Prerequisites

Before you begin, you need to have the following resources and accounts:

* GitHub.com user account
* Service principal in Microsoft Azure account with Contributor and User Access Administrator roles at the subscription scope
* SSL/TLS certificate in PKCS12 (.pfx) format for the ArcGIS Enterprise domain name
* ArcGIS Online user account to download ArcGIS Enterprise installation media from [MyEsri](https://my.esri.com)
* (For Kubernetes platform) Docker Hub account that has access to private repositories with ArcGIS Enterprise on Kubernetes container images
* (For Kubernetes platform) Microsoft Azure user account to administer Azure Managed Grafana

## Step 1: Create a Private GitHub Repository

This step creates a new private GitHub repository for ArcGIS Enterprise from the template repository.

### 1.1 Log in to the GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser and log in to your GitHub.com account.

### 1.2 Create a new private repository from template

Open the https://github.com/esri/arcgis-gitops URL in a web browser, click on the "Use this template" green button, and select "Create a new repository" from the dropdown menu.

Select the repository owner, enter "gitops-demo" as repository name and "Getting started with ArcGIS GitOps" as description, change the visibility to "Private", and click the "Create repository" button.

| ![Create repository](images/getting-started-azure/create-repository.png "Create repository")
|-|

## Step 2: Create Blob Container for Terraform Backend

This step installs Azure CLI in a GitHub codespace and uses it to create an Azure storage account and a blob container for Terraform backend that will be used by the workflows.

### 2.1 Create a codespace in the new repository

In the new repository, click the green "<> Code" button, switch to the "Codespaces" tab,  and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/getting-started-azure/create-codespace.png "Create codespace")
|-|

### 2.2 Install Azure CLI in the codespace

In the codespace, click on the "Terminal" tab in the bottom panel and run the following commands:

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### 2.3 Log in to Azure

Run the following commands, replacing `<client id>`, `<client secret>`, and `<tenant id>` with the service principal's credentials:

```bash
az login --service-principal --username <client id> --password <client secret> --tenant <tenant id>
```

List all subscriptions for the tenant:

```bash
az account subscription list
```

Output:

```json
[
  {
    "authorizationSource": "RoleBased",
    "displayName": "Azure subscription",
    "id": "/subscriptions/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "state": "Enabled",
    "subscriptionId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "subscriptionPolicies": {
      "locationPlacementId": "Public_2014-09-01",
      "quotaId": "MSDNDevTest_2014-09-01",
      "spendingLimit": "Off"
    }
  }
]
```

Note "subscriptionId" value of the subscription you want to use.

Check that the service principal is in the "Contributor" and "User Access Administrator" roles in the subscription:

```bash
az role assignment list  --all --assignee <client id> --query "[].{roleDefinitionName:roleDefinitionName scope:scope}" --output tsv
```

Output:

```text
Contributor   /subscriptions/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
User Access Administrator   /subscriptions/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
```

Set the current subscription:

```bash
az account set --subscription <subscription id>
```

### 2.4 Create an Azure storage account and a blob container for Terraform backend

Create a resource group for the Azure storage account in East US region by running the following command:

```bash
az group create --name gitops-demo --location eastus
```

> Names and display names of the available Azure locations can be listed by running `az account list-locations --query "[].{name:name displayName:displayName}" --output tsv` command.

Run the following command replacing `<storage account name>` with a globally unique name:

```bash
az storage account create --name <storage account name> --resource-group gitops-demo
```

> NOTE: Storage account name must be between 3 and 24 characters in length and use numbers and lower-case letters only.

Replace `<storage account name>` with the storage account name and run the following command to create blob container "tfbackend" in the storage account:

```bash
az storage container create --name tfbackend --account-name <storage account name> --auth-mode login
```

Replace `<client id>`, `<subscription id>`, and `<storage account name>` with the service principal client ID, subscription ID, and the storage account name in the following command and run the command to grant the service principal required access to the blob container:

```bash
az role assignment create --role "Storage Blob Data Owner" --assignee <client id> --scope /subscriptions/<subscription id>/resourceGroups/gitops-demo/providers/Microsoft.Storage/storageAccounts/<storage account name>/blobServices/default/containers/tfbackend
```

Check that the service principal has been granted the required access to the blob container by running the following command:

```bash
az role assignment list --assignee <client id> --scope /subscriptions/<subscription id>/resourceGroups/gitops-demo/providers/Microsoft.Storage/storageAccounts/<storage account name>/blobServices/default/containers/tfbackend
```

Wait for the role assignment to propagate, which may take a few minutes.

## Step 3: Configure GitHub Repository Settings

This step configures and validates secrets and variables in the repository settings used by the GitHub Actions workflows to retrieve Azure, ArcGIS Online, and Docker Hub credentials and other configuration properties.

### 3.1 Configure secrets and variables for GitHub Actions in the repository settings

Open the new repository settings by clicking on the "Settings" tab in the repository, then click on "Secrets and Variables" menu item from "Security" section of the left sidebar, and select "Actions" from the dropdown menu.

* Click on the "New repository secret" button, enter `AZURE_CLIENT_ID` into the "Name" field, enter the service principal client ID into the "Secret" field, and click the "Add secret" button.
* Add `AZURE_CLIENT_SECRET` secret with the service principal client secret.
* Add `AZURE_TENANT_ID` secret with the Microsoft Entra tenant ID.
* Add `ARCGIS_ONLINE_USERNAME` secret with the ArcGIS Online username.
* Add `ARCGIS_ONLINE_PASSWORD` secret with the ArcGIS Online user password.
* Add `ENTERPRISE_ADMIN_EMAIL` secret with the enterprise administrator e-mail address.

For Kubernetes:

* Add `CONTAINER_REGISTRY_USER` secret with the Docker Hub username.
* Add `CONTAINER_REGISTRY_PASSWORD` secret with the Docker Hub user password.

Switch the "Secrets"/"Variables" tab to "Variables".

* Click on the "New repository variable" button, enter `AZURE_DEFAULT_REGION` into the "Name" field, enter "East US" into the "Value" field, and click the "Add variable" button.
* Add `AZURE_SUBSCRIPTION_ID` variable with the Azure subscription ID.
* Add `TERRAFORM_BACKEND_STORAGE_ACCOUNT_NAME` variable with the Azure storage account name of Terraform backend.
* Add `TERRAFORM_BACKEND_CONTAINER_NAME` variable set to "tfbackend".

> If you need to use an Azure region other than East US, check if the region is supported by [Application Gateway for Containers](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview#supported-regions).

| ![Create secrets and variables](images/getting-started-azure/actions-secrets-and-variables.png "Create secrets and variables")
|-|

### 3.2 Validate the Azure service principal, ArcGIS Online, and Docker Hub credentials

Click on "Actions" tab in the repository, select "validate-settings-azure" workflow on the left sidebar, click "Run workflow" on the right, and click the "Run workflow" button to run the workflow. Reload the web page and wait until the workflow run is completed. The workflow will succeed if the credentials are valid.

| ![Run validate-settings-azure workflow](images/getting-started-azure/run-validate-settings-azure.png "Run validate-settings-azure workflow")
|-|

> NOTE: Azure RBAC changes may take several minutes to propagate. If you see `AuthorizationPermissionMismatch` during validation, wait a few minutes and rerun the validation workflow.

## Step 4: Provision Core Azure Resources for the ArcGIS Enterprise

This step runs "arcgis-enterprise-core" template workflows to provision the core Azure resources for an ArcGIS Enterprise.

### 4.1 Enable the required workflows

Switch back to the codespace browser tab and run the following commands to copy the required workflows to `.github/workflows` directory:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r azure/arcgis-enterprise-core/workflows/* .github/workflows/
```

```bash
git add --all
```

```bash
git commit -m "Enable arcgis-enterprise-core workflows"
```

```bash
git push origin main
```

List the available workflows in the repository:

```bash
gh workflow list
```

Output:

```text
NAME                                STATE   ID       
enterprise-automation-chef-azure-destroy  active  204358554
enterprise-automation-chef-azure          active  204358555
enterprise-core-azure-destroy             active  204358556
enterprise-core-azure                     active  204358557
enterprise-ingress-azure-destroy          active  204358558
enterprise-ingress-azure                  active  204358559
enterprise-k8s-cluster-azure-destroy      active  204358560
enterprise-k8s-cluster-azure              active  204358561
validate-settings-aws                     active  204336023
validate-settings-azure                   active  204336024
verify-enterprise-config-aws              active  204336025
verify-enterprise-config-azure            active  204336026
```

### 4.2 Provision core Azure resources for the ArcGIS Enterprise

This step creates networking, storage, and identity Azure resources shared across multiple deployments of an ArcGIS Enterprise.

Click on the "Actions" tab in the repository, refresh the web page, select "enterprise-core-azure" workflow on the left sidebar, click "Run workflow" on the right, and click the "Run workflow" button.

### 4.3 Create resources for configuration management using Chef Cookbooks for ArcGIS

> This step is required for ArcGIS Enterprise on Windows and Linux deployments.

Click on the "Actions" tab in the repository, select "enterprise-automation-chef-azure" workflow on the left sidebar, click "Run workflow" on the right, and click the "Run workflow" button.

### 4.4 Create Azure Application Gateway for the ArcGIS Enterprise

> This step is required for ArcGIS Enterprise on Windows and Linux deployments.

Upload the SSL certificate file to the `/workspaces/gitops-demo/config/certificates` directory. In the EXPLORER sidebar of the codespace window, click on the "config" folder, then right-click on the "certificates" folder, and select "Upload..." from the context menu. In the file selector dialog window, navigate to the SSL certificate files location, select the certificate and click the "Open" button to upload the file.

Get the Key Vault name created by "enterprise-core-azure" workflow by running the following command.

```bash
az keyvault list --query "[?tags.ArcGISEnterpriseID=='<enterprise_id>']" -o table
```

> Replace `<enterprise_id>` with the ArcGIS Enterprise ID used in your deployment.
> The default value of `<enterprise_id>` is `arcgis`.
  
Import SSL certificate for the ArcGIS Enterprise domain name in the enterprise's Key Vault:

```bash
az keyvault certificate import --vault-name <Key Vault Name> --name <Certificate Name> --file <Certificate File Path> --password <Pfx File Password> --output tsv --query sid
```

Note the secret ID of the imported certificate from the command output.

Open the `config/azure/arcgis-enterprise-core/ingress.tfvars.json` file in an editor and update the following properties:

* Set the "ssl_certificate_secret_id" property to the secret ID of the SSL certificate.
  > It is recommended to use a secret identifier that does not specify a version, enabling automatic certificate rotation by Application Gateway when a newer version is available in Key Vault.
* Set the "ingress_fqdn" property to the ArcGIS Enterprise domain name.

Commit and push the changes to the repository:

```bash
git add --all
```

```bash
git commit -m "Update ingress.tfvars.json"
```

```bash
git push origin main
```

Click on "Actions" tab in the repository, select "enterprise-ingress-azure" workflow on the left sidebar, click "Run workflow" on the right, and click the "Run workflow" button.

After the workflow run is complete, retrieve the public IP address of Application Gateway load balancer of the ingress deployment from the workflow outputs "public_ip_address" in the log or by running the following command:

```bash
az network public-ip list --query "[?tags.ArcGISEnterpriseID=='<enterprise_id>' && tags.ArcGISIngressID=='enterprise-ingress']"
```

Create an A record for the load balancer's public IP address in the DNS server managing the base ArcGIS Enterprise domain name.

### 4.5 Provision AKS cluster

> This step is required for ArcGIS Enterprise on Kubernetes deployments.

Register the required Azure providers by running the following commands:

```bash
az provider register --namespace Microsoft.Monitor --wait
```

```bash
az provider register --namespace Microsoft.Dashboard --wait
```

```bash
az provider register --namespace Microsoft.NetworkFunction --wait
```

```bash
az provider register --namespace Microsoft.ServiceNetworking --wait
```

Run GitHub Actions workflow enterprise-k8s-cluster-azure to deploy an Azure Kubernetes Service (AKS) cluster that meets the ArcGIS Enterprise on Kubernetes system requirements.

Click on "Actions" tab in the repository, select "enterprise-k8s-cluster-azure" workflow on the left sidebar, click "Run workflow" on the right, and click the "Run workflow" button.

Once the workflow run is complete, run the following command in the codespace terminal to list the created Azure resources:

```bash
az resource list --resource-group <enterprise_id>-k8s-cluster --query "[].{type:type name:name}" --output tsv
```

Output:

```text
Microsoft.ContainerService/managedClusters      arcgis
Microsoft.ManagedIdentity/userAssignedIdentities        azure-alb-identity
Microsoft.Monitor/accounts      arcgis-enterprise
Microsoft.ServiceNetworking/trafficControllers  arcgis
Microsoft.Network/privateDnsZones       privatelink.azurecr.io
Microsoft.ContainerRegistry/registries  arcgis214c33f19674fa7f
Microsoft.AlertsManagement/prometheusRuleGroups UXRecordingRulesRuleGroup - arcgis-enterprise
Microsoft.Dashboard/grafana     arcgis
Microsoft.AlertsManagement/prometheusRuleGroups NodeRecordingRulesRuleGroup - arcgis
Microsoft.AlertsManagement/prometheusRuleGroups KubernetesRecordingRulesRuleGroup - arcgis
Microsoft.Network/privateEndpoints      arcgis214c33f19674fa7f-private-endpoint
Microsoft.Network/privateDnsZones/virtualNetworkLinks   privatelink.azurecr.io/acr-private-dns-zone-vnet-link
Microsoft.Network/networkInterfaces     arcgis214c33f19674fa7f-private-en.nic.43d62ffc-619a-4dff-85af-0806094bd618
Microsoft.ServiceNetworking/trafficControllers/associations     arcgis/arcgis
```

Retrieve the AKS cluster access credentials into the .kube/config file so kubectl can use them:

```bash
az aks get-credentials --resource-group <enterprise_id>-k8s-cluster --name <enterprise_id> --overwrite-existing
```

Test connection to the AKS cluster:

```bash
kubectl get nodes
```

Output:

```text
NAME                              STATUS   ROLES    AGE   VERSION
aks-default-21074325-vmss000000   Ready    <none>   13m   v1.35.3
aks-default-21074325-vmss000001   Ready    <none>   13m   v1.35.3
aks-default-21074325-vmss000002   Ready    <none>   13m   v1.35.3
aks-default-21074325-vmss000003   Ready    <none>   13m   v1.35.3
aks-default-21074325-vmss000004   Ready    <none>   13m   v1.35.3
```

Replace `<user object id>` with the Azure user account object ID and `<subscription id>` with the Azure subscription ID and run the following command to assign the user "Grafana Admin" role in "<enterprise_id>" Azure Managed Grafana instance:

```bash
az role assignment create --assignee-object-id "<user object id>" --assignee-principal-type user --role "Grafana Admin" --scope "/subscriptions/<subscription id>/resourceGroups/<enterprise_id>-k8s-cluster/providers/Microsoft.Dashboard/grafana/<enterprise_id>"
```

> If the service principal has permissions to query Microsoft Entra ID, you also can use the user's sign-in name instead of object ID with `--assignee` parameter.

Retrieve the Grafana endpoint URL from the workflow run log or from the output of the following command:

```bash
az grafana show --resource-group <enterprise_id>-k8s-cluster --name <enterprise_id>
```

Open the URL in a web browser and log in to Grafana with the Microsoft Entra ID user.

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.

Next steps:

* [Deploy Base ArcGIS Enterprise on Linux in Azure](Deploy-Base-ArcGIS-Enterprise-on-Linux-in-Azure)
* [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure)
* [Deploy ArcGIS Enterprise on Kubernetes in Azure](Deploy-ArcGIS-Enterprise-on-Kubernetes-in-Azure)

Follow [Destroy Enterprise in Azure](Destroy-Enterprise-in-Azure) walkthrough to destroy the deployment and clean up the resources created during this walkthrough.
