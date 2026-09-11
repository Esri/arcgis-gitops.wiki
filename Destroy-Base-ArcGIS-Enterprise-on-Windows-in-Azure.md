This walkthrough will guide you through the process of destroying a base ArcGIS Enterprise deployment in Microsoft Azure that was deployed with [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.

The walkthrough uses [azure/arcgis-enterprise-base-windows](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-enterprise-base-windows) template.

Duration: about 15 minutes

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the ArcGIS Enterprise must be created and properly configured.
* A base ArcGIS Enterprise on Windows must be deployed in the enterprise using [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.

You will need the following resources and accounts:

* GitHub.com user account
* Service principal in Microsoft Azure account with Contributor and User Access Administrator roles at the subscription scope

## Step 1: Create and Configure a Codespace

This step creates a codespace in the "gitops-demo" repository.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select the "gitops-demo" private repository from the "Your repositories" list.

### 1.2 Create a codespace workspace

In the "gitops-demo" repository, click the green `<> Code` button, switch to the "Codespaces" tab, and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

> Instead of creating a codespace, you can also reuse the codespace created in [Getting Started in Azure](Getting-Started-in-Azure) walkthrough if it is still available. In this case, you can skip this step.

## Step 2: Destroy the Base ArcGIS Enterprise Deployment

This step cleans up the Azure resources used by the base ArcGIS Enterprise deployment.

### 2.1 Back up the deployment

Before destroying the deployment, it is recommended to create a backup of the deployment.

Run the "enterprise-base-windows-azure-backup" workflow in the GitHub Actions tab of the repository with the main branch to back up the deployment.

### 2.2 Destroy the deployment

Run the "enterprise-base-windows-azure-destroy" workflow with the main branch to destroy the base ArcGIS Enterprise deployment.

> The workflow does not destroy the deployment's backups.

## Step 3: Update the Configuration Files

This step updates the configuration files in the "gitops-demo" repository to remove the base ArcGIS Enterprise deployment from the enterprise.

### 3.1 Remove the deployment from the enterprise index

In the EXPLORER sidebar of the codespace window, click on the "config" folder and then on the "azure" subfolder. Double-click on "enterprise-index.json" file to open it in the editor.

Remove the "arcgis-enterprise-base-windows" entry from the "deployments" property array in `config/azure/enterprise-index.json` file.

```bash
git add --all
```

```bash
git commit -m "Remove arcgis-enterprise-base-windows from enterprise-index.json"
```

```bash
git push origin main
```

## Conclusion

This walkthrough demonstrated how to destroy a base ArcGIS Enterprise deployment in Microsoft Azure that was deployed with [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough.
