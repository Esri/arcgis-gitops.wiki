This walkthrough will guide you through the process of initial deployment of a highly available ArcGIS Notebook Server 12.2 on Red Hat Enterprise Linux 9.5 operating system in Microsoft Azure using GitHub Actions.

The ArcGIS Notebook Server is federated with Portal for ArcGIS of the base ArcGIS Enterprise deployment and uses the base deployment's Application Gateway.

The walkthrough uses [azure/arcgis-notebook-server-linux](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux) template.

Duration: about 1.5 hour

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the ArcGIS Enterprise must be created and properly configured.
* A base ArcGIS Enterprise deployment must be created using arcgis-enterprise-base-windows or arcgis-enterprise-base-linux template.

Refer to the [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough for detailed instructions.

You will need the following resources and accounts:

* GitHub.com user account
* Software authorization file for ArcGIS Notebook Server 12.2 Standard or Advanced license

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select "gitops-demo" private repository from the "Your repositories" list.

### 1.2 Create a codespace workspace in the new repository

In the "gitops-demo" repository, click the green `<> Code` button, switch to the "Codespaces" tab, and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/arcgis-notebook-server-linux-azure/create-codespace.png "Create codespace")
|-|

> Instead of creating a codespace, you can also reuse the codespace created in [Deploy Base ArcGIS Enterprise on Windows in Azure](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-Azure) walkthrough if it is still available. In this case, you can skip this step and go to Step 2.

## Step 2: Enable the Required Workflows

This step enables all workflows in the arcgis-notebook-server-linux template by copying them to `.github/workflows` directory.

### 2.1 Copy the required workflows to `.github/workflows` directory

Switch back to the codespace browser tab and run the following commands:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r azure/arcgis-notebook-server-linux/workflows/* .github/workflows/
```

```bash
git add --all
```

```bash
git commit -m "Enable arcgis-notebook-server-linux workflows"
```

```bash
git push origin main
```

## Step 3: Update Config Files

This step updates the configuration files used by the workflows.

### 3.1 Update image.vars.json file

Update config/azure/arcgis-notebook-server-linux/image.vars.json config file to specify the ArcGIS Notebook Server version and patches to be installed.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then on "azure" subfolder, and then on "arcgis-notebook-server-linux" subfolder. Double-click on "image.vars.json" file to open it in the editor.

Set "arcgis_version" value to "12.2".

### 3.2 Update infrastructure.tfvars.json file

If the base ArcGIS Enterprise deployment was created using arcgis-enterprise-base-linux template,
change "portal_deployment_id" property in config/azure/arcgis-notebook-server-linux/infrastructure.tfvars.json file to "enterprise-base-linux". If the base deployment was created using arcgis-enterprise-base-windows template, keep "portal_deployment_id" property value as "enterprise-base-windows".

### 3.3 Update application.tfvars.json file

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "authorization" folder, select "New Folder..." from the context menu, and enter "12.2" as the folder name. Right-click on the new "12.2" folder, and select "Upload..." from the context menu. In the file selector dialog window, navigate to the ArcGIS Notebook Server authorization file location, select the file and click "Open" button to upload the file to the workspace.

Open config/azure/arcgis-notebook-server-linux/application.tfvars.json file in the editor and update the following properties:

* Set "arcgis_version" value to "12.2".
* Replace "notebook_server_authorization_file_path" property value with the uploaded authorization file path `"~/config/authorization/12.2/<authorization file name>"`.

> The workflows link '~/config/' path to the repository's 'config/' directory.

### 3.4 Update enterprise-index.json file

Add "arcgis-notebook-server-linux" to "deployments" property values in config/azure/enterprise-index.json file.

### 3.5 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Update config files"
```

```bash
git push origin main
```

### 3.6 Verify the configuration files

Run "verify-enterprise-config-azure" workflow to verify the enterprise configuration.

Click on "Actions" tab in the repository, select "verify-enterprise-config-azure" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 4: Deploy ArcGIS Notebook Server

This step runs the workflows to [build ArcGIS Notebook Server Image](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux/image), [provision Azure resources for the deployment](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux/infrastructure), [configure ArcGIS Notebook Server](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux/application), test and [backup](https://github.com/Esri/arcgis-gitops/tree/main/azure/arcgis-notebook-server-linux/backup) the deployment.

### 4.1 Build Azure VM image for the deployment

Run "notebook-server-linux-azure-image" workflow that creates Azure VM image for the ArcGIS Notebook Server deployment.

Wait for the workflow to complete.

### 4.2 Provision Azure resources for the deployment

Run "notebook-server-linux-azure-infrastructure" workflow that creates Azure resources for ArcGIS Notebook Server deployment.

Wait for the workflow to complete.

### 4.3 Configure the deployment's applications

Run "notebook-server-linux-azure-application" workflow to configure the ArcGIS Notebook Server deployment.

After the workflow run is complete, the ArcGIS Notebook Server deployment will be accessible at `https://<deployment FQDN>/notebooks` URL.

### 4.4 Test the deployment

Run "notebook-server-linux-azure-test" workflow.

### 4.5 Backup the deployment

Run "notebook-server-linux-azure-backup" workflow.

| ![arcgis-notebook-server-linux template workflows](images/arcgis-notebook-server-linux-azure/arcgis-notebook-server-linux-workflows.png "arcgis-notebook-server-linux template workflows")
|-|

### 4.6 Open the deployment's Azure Monitor dashboard

Sign in to the [Azure Portal](https://portal.azure.com/), navigate to "Shared dashboards" in "Dashboard hub" page, and select the "arcgis-notebook-server-linux" dashboard.

| ![arcgis-notebook-server-linux Azure Monitor dashboard](images/arcgis-notebook-server-linux-azure/arcgis-notebook-server-linux-dashboard.png "arcgis-notebook-server-linux Azure Monitor dashboard")
|-|

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.

Follow [Destroy ArcGIS Notebook Server on Linux in Azure](Destroy-ArcGIS-Notebook-Server-on-Linux-in-Azure) walkthrough to destroy the deployment and clean up the resources created during this walkthrough.
