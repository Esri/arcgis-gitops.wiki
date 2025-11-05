This walkthrough will guide you through the process of destroying base ArcGIS Enterprise deployments in Microsoft Azure that were deployed with [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.

The walkthrough uses [azure/arcgis-enterprise-base-windows](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-enterprise-base-windows) template.

Duration: about 15 minutes

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the site must be created and properly configured.
* A highly available base ArcGIS Enterprise on Windows operating system must be deployed in the site using [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.

You will need the following resources and accounts:

* GitHub.com user account
* Service principal in Microsoft Azure account with Owner role

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository, installs Azure CLI, and logs into the Azure account.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select the "gitops-demo" private repository from the "Your repositories" list.

### 1.2 Create a codespace workspace

In the "gitops-demo" repository, click the green "Code" button, switch to the "Codespaces" tab, and click the "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

> Note that instead of creating a codespace, you can also reuse the codespace created in [Getting Started in Azure](Getting-Started-in-Azure) walkthrough if it is still available. In this case, you can skip this step and go to Step 2.

### 1.3 Install Azure CLI in the codespace

In the codespace, click on the "Terminal" tab in the bottom panel, and run the following commands:

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### 1.4 Log in to Azure

Run the following commands, replacing `<client id>`, `<client secret>`, and `<tenant id>` by the service principal's credentials:

```bash
az login --service-principal --username <client id> --password <client secret> --tenant <tenant id>
```

## Step 2: Destroy the Base ArcGIS Enterprise Deployment

This step cleans up the Azure resources used by the base ArcGIS Enterprise deployment.

### 2.1 Back up the deployment

Before destroying the deployment, it is recommended to create a backup of the deployment. The backup will be stored in the site's backups Azure Blob Storage.

Run "enterprise-base-windows-azure-backup" workflow in the GitHub Actions tab of the repository with the main branch to back up the deployment.

### 2.2 Destroy the deployment

Run "enterprise-base-windows-azure-destroy" workflow with the main branch to destroy the base ArcGIS Enterprise deployment.

> Note that the workflow does not destroy the deployment's backups.

## Step 3: Update the Configuration Files

This step updates the configuration files in the "gitops-demo" repository to remove the base ArcGIS Enterprise deployment from the site.

### 3.1 Remove the deployment from the site index

In the EXPLORER sidebar of the codespace window, click on the "config" folder and then on "azure" subfolder. Double-click on "site-index.json" file to open it in the editor.

Remove the "arcgis-enterprise-base-windows" entry from the "deployments" property array in `config/azure/site-index.json` file.

### 3.2 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Removed arcgis-enterprise-base-windows from site-index.json"
```

```bash
git push origin main
```

## Conclusion

This walkthrough demonstrated how to destroy a base ArcGIS Enterprise deployment in Microsoft Azure that was deployed with [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.
