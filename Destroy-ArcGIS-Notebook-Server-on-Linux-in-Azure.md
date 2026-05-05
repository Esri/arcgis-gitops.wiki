This walkthrough will guide you through the process of destroying deployments of ArcGIS Notebook Server in Microsoft Azure that were deployed with [Deploy ArcGIS Notebook Server on Linux in Azure](Deploy-ArcGIS-Notebook-Server-on-Linux-in-Azure) walkthrough.

The walkthrough uses [azure/arcgis-notebook-server-linux](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux) template.

Duration: about 15 minutes

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the ArcGIS Enterprise must be created and properly configured.
* ArcGIS Notebook Server on Linux operating system must be deployed using [Deploy ArcGIS Notebook Server on Linux in Azure](Deploy-ArcGIS-Notebook-Server-on-Linux-in-Azure) walkthrough.

You will need the following resources and accounts:

* GitHub.com user account

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select "gitops-demo" private repository from the "Your repositories" list.

### 1.2 Create a codespace workspace in the new repository

In the "gitops-demo" repository, click the green `<> Code` button, switch to the "Codespaces" tab, and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

> Instead of creating a codespace, you can also reuse the codespace created by a previous walkthrough if it is still available. In this case, you can skip this step and go to Step 2.

## Step 2: Destroy the ArcGIS Notebook Server Deployment

This step cleans up the Azure resources used by the ArcGIS Notebook Server deployment.

### 2.1 Backup the deployment

Before destroying the deployment, it is recommended to create a backup of the deployment. The backup will be stored in the enterprise's backups storage account.

Run "notebook-server-linux-azure-backup" workflow in the GitHub Actions tab of the repository with the main branch to back up the deployment.

### 2.2 Destroy the deployment

Run "notebook-server-linux-azure-destroy" workflow with the main branch to destroy the ArcGIS Notebook Server deployment.

> The workflow does not destroy the deployment's backups.

## Step 3: Update the Configuration Files

This step updates the configuration files in the "gitops-demo" repository to remove the ArcGIS Notebook Server deployment from the enterprise.

### 3.1 Remove the deployment from the enterprise index

In the EXPLORER sidebar of the codespace window, click on "config" folder and then on "azure" subfolder. Double-click on "enterprise-index.json" file to open it in the editor.

Remove "arcgis-notebook-server-linux" entry from the "deployments" property array in `config/azure/enterprise-index.json` file.

### 3.2 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Removed arcgis-notebook-server-linux from enterprise-index.json"
```

```bash
git push origin main
```

## Conclusion

This walkthrough demonstrated how to destroy a deployment of ArcGIS Notebook Server in Azure that was deployed with [Deploy ArcGIS Notebook Server on Linux in Azure](Deploy-ArcGIS-Notebook-Server-on-Linux-in-Azure) walkthrough.
