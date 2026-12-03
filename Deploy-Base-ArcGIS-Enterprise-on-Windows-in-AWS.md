This walkthrough will guide you through the process of initial deployment of base ArcGIS Enterprise on Windows Server 2025 operating system in Amazon Web Services (AWS) using GitHub Actions.

The walkthrough uses [aws/arcgis-enterprise-base-windows](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-windows) template.

Duration: about 4 hours

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the ArcGIS Enterprise must be created and properly configured.
* The core resources for the ArcGIS Enterprise must be provisioned in the AWS account.

Refer to the [Getting Started in AWS](Getting-Started-in-AWS) walkthrough for detailed instructions.

You will need the following resources and accounts:

* GitHub.com user account
** Access keys of an administrative AWS user with permissions to update IAM users and create SSM sessions (IAMFullAccess and AmazonSSMFullAccess AWS managed IAM policies)
* Software authorization files for ArcGIS Server and Portal for ArcGIS 12.2

> Note that "gitops-demo" IAM user used by the GitHub Actions workflows was created and the user's access keys were set in the GitHub Actions secrets of the "gitops-demo" repository by the [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository, installs AWS CLI v2, and configures it with the AWS account access keys.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select "gitops-demo" private repository from the "Your repositories" list.

### 1.2 Create a codespace workspace in the new repository

In the "gitops-demo" repository, click the green `<> Code` button, switch to the "Codespaces" tab, and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/arcgis-enterprise-base-windows-aws/create-codespace.png "Create codespace")
|-|

> Instead of creating a codespace, you can also reuse the codespace created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough if it is still available. In this case, you can skip this step and go to Step 1.5.

### 1.3 Install AWS CLI v2 in the codespace

In the codespace, click on the "Terminal" tab in the bottom panel, and run the following commands:

```bash
cd /tmp
```

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

```bash
unzip awscliv2.zip
```

```bash
sudo ./aws/install
```

Output:

```text
You can now run: /usr/local/bin/aws --version
```

### 1.4 Configure the AWS CLI

Run the following commands and enter the administrative AWS account user's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

### 1.5 Install the Session Manager plugin for the AWS CLI

Session Manager plugin is required to use AWS Systems Manager (SSM) Session Manager to connect to the EC2 instances of the deployment.

Run the following commands in the codespace terminal:

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"
```

```bash
sudo dpkg -i session-manager-plugin.deb
```

## Step 2: Enable the Required Workflows

This step enables all the arcgis-enterprise-base-windows template workflows by copying them to `.github/workflows` directory and attaches the required IAM policies to gitops-demo IAM user.

### 2.1 Copy the required workflows to `.github/workflows` directory

Switch back to the codespace browser tab and run the following commands:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r aws/arcgis-enterprise-base-windows/workflows/* .github/workflows/
```

```bash
git add --all
```

```bash
git commit -m "Enable arcgis-enterprise-base-windows workflows"
```

```bash
git push origin main
```

### 2.2 Attach the policies to the IAM user

Attach the policies required for running the workflows used by this walkthrough to gitops-demo IAM user.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseApplication --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseImage --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure --user-name gitops-demo
```

## Step 3: Set Secrets and Update Config Files

This step sets the GitHub Actions secrets, updates the configuration files used by the template workflows, uploads the required software authorization files, pushes the changes to the main branch of the repository, and verifies the enterprise configuration.

### 3.1 Configure GitHub Actions secrets

Open the new repository settings by clicking on the `Settings` tab in the repository, then click on "Secrets and Variables" menu item from "Security" section of the left sidebar, and select "Actions" from the dropdown menu.

* Click on "New repository secret" button, enter `ENTERPRISE_ADMIN_USERNAME` into the "Name" field, enter the ArcGIS Enterprise administrator user name into the "Value" field, and click "Add secret" button.
  > The user name must be between 6 and 128 characters long and can consist only of uppercase and lowercase ASCII letters, numbers, and dots (.).
* Add `ENTERPRISE_ADMIN_PASSWORD` secret with the ArcGIS Enterprise administrator user password.
  > The password must be between 8 and 128 characters long and can consist only of uppercase and lowercase ASCII letters, numbers, and dots (.).
* Add `RUN_AS_PASSWORD` secret with password of 'arcgis' windows user account.
  > The password must be at least 8 characters long, include at least three of the four character types: uppercase letters, lowercase letters, numbers, and special characters. Additionally, passwords should not contain the account name ('arcgis').

### 3.2 Update image.vars.json file

Update config/aws/arcgis-enterprise-base-windows/image.vars.json config file to specify the ArcGIS Enterprise version and patches to be installed.

In EXPLORER sidebar of the codespace window, click on "config" folder, then on "aws" subfolder, and then on "arcgis-enterprise-base-windows" subfolder. Double-click on "image.vars.json" file to open it in the editor.

* Change "arcgis_version" value to "12.2".

### 3.3 Update application.tfvars.json file

Upload the ArcGIS Server and Portal for ArcGIS 12.2 authorization files to the "config/authorization/12.2/" directory in the codespace workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "authorization" folder, select "New Folder..." from the context menu, and enter "12.2" as the folder name. Right-click on the new "12.2" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the authorization files location, select the files, and click "Open" button to upload the files to the workspace.

Open config/aws/arcgis-enterprise-base-windows/application.tfvars.json file in the editor and update the following properties:

* Change "arcgis_version" value to "12.2".
* Replace "portal_authorization_file_path" property with the uploaded authorization file paths `"~/config/authorization/12.2/<portal authorization file name>"`.
* Replace "server_authorization_file_path" property with the uploaded authorization file paths `"~/config/authorization/12.2/<server authorization file name>"`.
* Replace "admin_full_name", "admin_description", "security_question_index", and "security_question_answer" with the initial ArcGIS Enterprise administrator account properties.

> The workflows link '~/config/' paths to the repository's 'config/' directory.

### 3.4 Update enterprise-index.json file

Replace the "deployments" property value in config/aws/enterprise-index.json file with `["arcgis-enterprise-base-windows"]`.

### 3.5 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Update arcgis-enterprise-base-windows config"
```

```bash
git push origin main
```

### 3.6 Verify the configuration files

Run "verify-enterprise-config-aws" workflow to verify the enterprise configuration.

Click on "Actions" tab in the repository, select "verify-enterprise-config-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 4: Deploy Base ArcGIS Enterprise

This step runs the workflows [build base ArcGIS Enterprise AMI](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-windows/image), [provision AWS resources for the deployment](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-windows/infrastructure), [configure base ArcGIS Enterprise](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-windows/application), test and [backup](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-windows/backup) the deployment.

### 4.1 Build base ArcGIS Enterprise AMIs

Run "enterprise-base-windows-aws-image" workflow that creates EC2 AMIs for the base ArcGIS Enterprise deployment.

Wait for the workflow run to complete.

### 4.2 Provision AWS Resources for the base ArcGIS Enterprise deployment

Run "enterprise-base-windows-aws-infrastructure" workflow that creates AWS resources for the base ArcGIS Enterprise deployment.

Wait for the workflow run to complete.

### 4.3 Configure the base ArcGIS Enterprise deployment

Run "enterprise-base-windows-aws-application" workflow to configure the base ArcGIS Enterprise deployment.

After the workflow run is complete, the base ArcGIS Enterprise deployment will be accessible at `https://<deployment FQDN>/portal`.

### 4.4 Test the deployment

Run "enterprise-base-windows-aws-test" workflow.

### 4.5 Login to the EC2 instances

To log in to the EC2 instances of the deployment, you can use AWS Systems Manager (SSM) Session Manager.

> SSM login requires an interactive terminal; it cannot be done through a non-interactive shell or script.

List the EC2 instances of the deployment:

```bash
aws ec2 describe-instances --filters "Name=tag:ArcGISEnterpriseID,Values=arcgis"  --filters "Name=tag:ArcGISDeploymentID,Values=enterprise-base-windows" --query "Reservations[*].Instances[*].{Instance:InstanceId,Name:Tags[?Key=='Name']|[0].Value}"
```

> Replace the `arcgis` tag value with the actual enterprise ID if the default enterprise ID is not used.

Start an SSM session with the "arcgis/enterprise-base-windows/primary" EC2 instance using Session Manager:

```bash
aws ssm start-session --target <instance-id>
```

Output:

```text
Starting session with SessionId: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Exit the SSM session:

```bash
exit
```

### 4.6 Backup the deployment

Run "enterprise-base-windows-aws-backup" workflow.

| ![arcgis-enterprise-base-windows template workflows](images/arcgis-enterprise-base-windows-aws/arcgis-enterprise-base-windows-workflows.png "arcgis-enterprise-base-windows template workflows")
|-|

### 4.7 Open the deployment's CloudWatch dashboard

Sign in to the [AWS Console](https://aws.amazon.com/console/) and open the URL https://console.aws.amazon.com/cloudwatch/home?#dashboards:name=arcgis-enterprise-base-windows in a web browser.

> The dashboard name is `<enterprise ID>-enterprise-base-windows`. Replace `<enterprise ID>` with the actual enterprise ID used in your deployment if the default enterprise ID is not used.

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.

Next steps:

* [Deploy ArcGIS Notebook Server on Linux in AWS](Deploy-ArcGIS-Notebook-Server-on-Linux-in-AWS)

Follow [Destroy Base ArcGIS Enterprise on Windows in AWS](Destroy-Base-ArcGIS-Enterprise-on-Windows-in-AWS) walkthrough to destroy the deployment and clean up the resources created during this walkthrough.
