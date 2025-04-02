This walkthrough will guide you through the process of initial deployment, disaster recovery, and patching of a highly available ArcGIS Server site in Amazon Web Services public cloud using GitHub Actions.

The walkthrough uses [aws/arcgis-site-core](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-site-core) and [aws/arcgis-server-linux](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux) templates.

Duration: about 2 hours

## Prerequisites

Before you begin, you need to have the following resources and accounts:

* GitHub.com user account
* Amazon Web Services (AWS) account administrator credentials
* ArcGIS Online user account credentials to download ArcGIS Server installation media from [MyEsri](https://my.esri.com)
* Software authorization file for ArcGIS Server 11.4
* Domain name for the ArcGIS Server site
* SSL/TLS certificate for the ArcGIS Server site domain name

## Step 1: Create Private GitHub Repository

This step creates new private GitHub repository for ArcGIS Enterprise site from the template repository.

### 1.1 Log in to your GitHub.com account

### 1.2 Create new private repository from https://github.com/esri/arcgis-gitops template

Open https://github.com/esri/arcgis-gitops URL in a web browser, click on `Use this template` green button, and select "Create a new repository" from the dropdown menu.

Select the repository owner, enter "gitops-demo" as repository name and "Getting started with ArcGIS GitOps" as description, change the visibility to "Private", and click "Create repository" button.

| ![Create repository](images/getting-started/create-repository.png "Create repository")
|-|

## Step 2: Create IAM User and S3 Bucket for Terraform Backend

This step installs AWS CLI in a GitHub codespace workspace and uses it to create an IAM user and a private S3 bucket for Terraform backend that will be used by the workflows.

### 2.1 Create a codespace workspace in the new repository

In the new repository, click the green "Code" button, switch the tab to "Codespaces",  and click "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/getting-started/create-codespace.png "Create codespace")
|-|

### 2.2 Install AWS CLI v2 in the codespace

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

### 2.3 Install the Session Manager plugin for the AWS CLI

Run the following commands in the codespace terminal:

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"
```

```bash
sudo dpkg -i session-manager-plugin.deb
```

### 2.4 Configure the AWS CLI

Run the following commands and enter the AWS account administrator's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

### 2.5 Create gitops-demo IAM user for the GitHub Actions workflows

Run the following command in the codespace terminal:

```bash
aws iam create-user --user-name gitops-demo
```

Output:

```json
{
    "User": {
        "Path": "/",
        "UserName": "gitops-demo",
        "UserId": "AIDAZXXXXX",
        "Arn": "arn:aws:iam::012345678900:user/gitops-demo",
        "CreateDate": "2024-12-22T19:46:10+00:00"
    }
}
```

### 2.6 Create access keys for gitops-demo IAM user

```bash
aws iam create-access-key --user-name gitops-demo
```

Output:

```json
{
    "AccessKey": {
        "UserName": "gitops-demo",
        "AccessKeyId": "AKIAZXXXXXXXXXXXX",
        "Status": "Active",
        "SecretAccessKey": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
        "CreateDate": "2024-12-22T19:50:16+00:00"
    }
}
```

Note the `AccessKeyId` and `SecretAccessKey` values for the gitops-demo IAM user.

### 2.7 Create an S3 bucket for Terraform backend

Run the following command replacing `<bucket name>` with a globally unique name and `<region ID>` with the AWS region ID:

```bash
aws s3api create-bucket --acl private --bucket <bucket name> --create-bucket-configuration LocationConstraint=<region ID>
```

Output:

```json
{
    "Location": "<bucket name>.s3.amazonaws.com/"
}
```

### 2.8 Grant gitops-demo IAM user access to the Terraform backend S3 bucket

Create "TerraformBackend" IAM policy:

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

```bash
aws iam create-policy --policy-name TerraformBackend --policy-document file://TerraformBackend.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for Terraform S3 backend"
```

Output:

```json
{
    "Policy": {
        "PolicyName": "TerraformBackend",
        "PolicyId": "ANPAZXXXXXXXXXXXX",
        "Arn": "arn:aws:iam::012345678900:policy/TerraformBackend",
        "Path": "/",
        "DefaultVersionId": "v1",
        "AttachmentCount": 0,
        "PermissionsBoundaryUsageCount": 0,
        "IsAttachable": true,
        "CreateDate": "2024-12-22T21:01:31+00:00",
        "UpdateDate": "2024-12-22T21:01:31+00:00",
        "Tags": [
            {
                "Key": "ArcGISSiteId",
                "Value": "arcgis"
            }
        ]
    }
}
```

> Before creating the policy, you can modify the policy document to restrict access to the specific S3 bucket instead of all buckets.

### 2.9 Attach "TerraformBackend" policy to "gitops-demo" IAM user

```bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend --user-name gitops-demo
```

## Step 3: Configure GitHub Repository Settings

This step configures and validates secrets and variables in the repository settings used by the GitHub Actions workflows to retrieve AWS and ArcGIS Online credentials and other properties.

### 3.1 Configure secrets and variables for GitHub Actions in the repository settings

Open the new repository settings by clicking on the `Settings` tab in the repository, then click on "Secrets and Variables" menu item from "Security" section of the left sidebar, and select "Actions" from the dropdown menu.

* Click on "New repository secret" button, enter `AWS_ACCESS_KEY_ID` into the "Name" field, enter the gitops-demo user's AWS Access Key ID into the "Value" field, and click "Add secret" button.

* Add `AWS_SECRET_ACCESS_KEY` secret with the AWS Secret Access Key.

* Add `ARCGIS_ONLINE_USERNAME` secret with the ArcGIS Online username.

* Add `ARCGIS_ONLINE_PASSWORD` secret with the ArcGIS Online user password.

Switch the "Secrets"/"Variables" tab to "Variables".

* Click on "New repository variable" button, enter `AWS_DEFAULT_REGION` into the "Name" field, enter the AWS Region ID into the "Value" field, and click "Add variable" button.

* Add `TERRAFORM_BACKEND_S3_BUCKET` variable with the Terraform backend S3 bucket name.

| ![Create secrets and variables](images/getting-started/actions-secrets-and-variables.png "Create secrets and variables")
|-|

### 3.2 Validate the AWS and ArcGIS Online credentials

Click on "Actions" tab in the repository, select "validate-settings-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button to run the workflow. Reload the web page and wait until the workflow run is completed. The workflow will succeed if the credentials are valid.

| ![Run validate-settings-aws workflow](images/getting-started/run-validate-settings-aws.png "Run validate-settings-aws workflow")
|-|

## Step 4: Activate the Required Workflows

This step copies the required workflows to `.github/workflows` directory, creates IAM policies for the workflows, attaches them to the IAM user, and lists the available workflows in the repository.

### 4.1 Copy the required workflows to `.github/workflows` directory

Switch back to the codespace browser tab and run the following commands:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r aws/arcgis-site-core/workflows/* .github/workflows/
```

```bash
cp -r aws/arcgis-server-linux/workflows/* .github/workflows/
```

```bash
git add --all
```

```bash
git commit -m "Enable workflows"
```

```bash
git push origin main
```

### 4.2 List the available workflows in the repository

```bash
gh workflow list
```

Output:

```text
NAME                              STATE   ID       
server-linux-aws-application      active  134673774
server-linux-aws-backup           active  134673775
server-linux-aws-destroy          active  134673776
server-linux-aws-image            active  134673777
server-linux-aws-infrastructure   active  134673778
server-linux-aws-restore          active  134673779
server-linux-aws-test             active  134673780
site-automation-chef-aws-destroy  active  134673781
site-automation-chef-aws          active  134673782
site-core-aws-destroy             active  134673783
site-core-aws                     active  134673784
site-k8s-cluster-aws-destroy      active  134673785
site-k8s-cluster-aws              active  134673786
validate-settings-aws             active  134658438
validate-settings-azure           active  134658439
```

### 4.3 Create IAM policies for the workflows and attach them to the IAM user

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseApplication --policy-document file://ArcGISEnterpriseApplication.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for ArcGIS Enterprise applications management workflows"
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseDestroy --policy-document file://ArcGISEnterpriseDestroy.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for destroying resources created by ArcGIS Enterprise infrastructure and application management workflows"
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseImage --policy-document file://ArcGISEnterpriseImage.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for creating EC2 AMIs for ArcGIS Enterprise deployments"
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseInfrastructure --policy-document file://ArcGISEnterpriseInfrastructure.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for ArcGIS Enterprise infrastructure management workflows"
```

```bash
aws iam create-policy --policy-name ArcGISSiteCore --policy-document file://ArcGISSiteCore.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-core-aws workflow"
```

```bash
aws iam create-policy --policy-name ArcGISSiteCoreDestroy --policy-document file://ArcGISSiteCoreDestroy.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-core-aws-destroy workflow" 
```

### 4.4 Attach the policies to the IAM user

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseApplication --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseDestroy --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseImage --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCore --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCoreDestroy --user-name gitops-demo
```

### 4.5 List the attached policies for the IAM user

```bash
aws iam list-attached-user-policies --user-name gitops-demo
```

Output:

```json
{
    "AttachedPolicies": [
        {
            "PolicyName": "ArcGISEnterpriseInfrastructure",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISEnterpriseInfrastructure"
        },
        {
            "PolicyName": "ArcGISEnterpriseApplication",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISEnterpriseApplication"
        },
        {
            "PolicyName": "ArcGISSiteCoreDestroy",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISSiteCoreDestroy"
        },
        {
            "PolicyName": "ArcGISEnterpriseDestroy",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISEnterpriseDestroy"
        },
        {
            "PolicyName": "ArcGISEnterpriseImage",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISEnterpriseImage"
        },
        {
            "PolicyName": "TerraformBackend",
            "PolicyArn": "arn:aws:iam::012345678900:policy/TerraformBackend"
        },
        {
            "PolicyName": "ArcGISSiteCore",
            "PolicyArn": "arn:aws:iam::012345678900:policy/ArcGISSiteCore"
        }
    ]
}
```

## Step 5: Update Config Files

This step updates the configuration files used by the workflows.

### 5.1 Update image.vars.json file

In EXPLORER sidebar of the codespace window, click on "config" folder, then on "aws" subfolder, and then on "arcgis-server-linux" subfolder. Double-click on "image.vars.json" file to open it in the editor.

Change "arcgis_version" value to "11.4" and "arcgis_server_patches" array to `["ArcGIS-114-S-SA-Patch-linux.tar"]`.

```json
{
    "arcgis_server_patches": [
        "ArcGIS-114-S-SA-Patch-linux.tar"
    ],
    "arcgis_version": "11.4",
    "deployment_id": "server",
    "instance_type": "m6i.2xlarge",
    "os": "rhel8",
    "root_volume_size": 100,
    "run_as_user": "arcgis",
    "site_id": "arcgis",
    "skip_create_ami": false,
    "install_webadaptor": false,
    "webadaptor_name": "arcgis"
}
```

### 5.2 Import the SSL/TLS certificate for ArcGIS Server site domain name to AWS Certificate Manager

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "certificates" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the SSL certificate files location, select the certificate, private key and chain files, and click "Open" button to upload the files to the workspace.

Run the following command in the codespace Terminal replacing arcgis-server.crt, arcgis-server.key, and arcgis-server.ca-bundle by the uploaded file names:

```bash
cd /workspaces/gitops-demo/config/certificates
```

```bash
aws acm import-certificate --certificate fileb://arcgis-server.crt --private-key fileb://arcgis-server.key --certificate-chain fileb://arcgis-server.ca-bundle --tags Key=ArcGISSiteId,Value=arcgis
```

Output:

```json
{
    "CertificateArn": "arn:aws:acm:us-west-2:012345678900:certificate/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

> Alternatively, you can provision the SSL certificate using AWS Certificate Manager.

### 5.3 Update infrastructure.tfvars.json file

Open config/aws/arcgis-server-linux/infrastructure.tfvars.json file in the editor and replace the "ssl_certificate_arn" property by the imported SSL certificate ARN.

### 5.4 Update application.tfvars.json file

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "authorization" folder, select "New Folder..." from the context menu, and enter "11.4" as the folder name. Right-clik on the new "11.4" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the ArcGIS Server authorization file location, select the file and click "Open" button to upload the file to the workspace.

Open config/aws/arcgis-server-linux/application.tfvars.json file in the editor and update the following properties:

* Change "arcgis_version" value to "11.4".
  
* Replace "server_authorization_file_path" property to the uploaded authorization file paths `"~/config/authorization/11.4/<authorization file name>"`.

* Set "deployment_fqdn" property to the ArcGIS Server deployment fully qualified domain name.

* Set "admin_username", "admin_password", and "admin_email" to the ArcGIS Server administrator account properties.

> The workflows link '~/config/' paths to the repository's '/config/' directory.

### 5.5 Update backup.tfvars.json and restore.tfvars.json files

Update the "admin_username" and "admin_password" properties in backup.tfvars.json and restore.tfvars.json files to match the ArcGIS Server administrator account properties specified in application.tfvars.json file.

### 5.6 Update site-index.json file

Replace the "deployments" property value in config/aws/site-index.json file by `["arcgis-server-linux"]`.

### 5.7 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Update config files"
```

```bash
git push origin main
```

### 5.8 Verify the configuration files

Run "verify-site-config-aws" workflow to verify the site configuration.

Click on "Actions" tab in the repository, select "verify-site-config-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 6: Deploy ArcGIS Server

This step runs the workflows to [provision the core AWS infrastructure](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-site-core/infrastructure-core), [build ArcGIS Server AMI](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/image), [provision AWS resources for the deployment](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/infrastructure), [configure ArcGIS Server](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/application), test and [backup](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/backup) the deployment.

### 6.1 Provision core AWS infrastructure

Click on "Actions" tab in the repository, refresh the web page, select "site-core-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 6.2 Build ArcGIS Server AMI

Run "server-linux-aws-image" workflow that creates EC2 AMI for the ArcGIS Server deployment.

### 6.3 Provision AWS Resources for the ArcGIS Server deployment

Run "server-linux-aws-infrastructure" workflow that creates AWS resources for ArcGIS Server deployment.

Retrieve DNS name of the load balancer created by the workflow from the workflow run log and create a CNAME record for it within the DNS server of the ArcGIS Server domain name.

| ![Run server-linux-aws-infrastructure workflow](images/getting-started/run-server-linux-aws-infrastructure.png "Run server-linux-aws-infrastructure workflow")
|-|

### 6.4 Configure the ArcGIS Server deployment

Run "server-linux-aws-application" workflow to configure the ArcGIS Server deployment.

The ArcGIS Server site will be accessible at the deployment FQDN `https://<deployment FQDN>/arcgis/manager`.

### 6.5 Test the deployment

Run "server-linux-aws-test" workflow.

| ![Workflow runs](images/getting-started/server-linux-aws-workflow-runs.png "Workflow runs")
|-|

### 6.6 Backup the deployment

Run "server-linux-aws-backup" workflow.

### 6.7 Open the deployment's CloudWatch dashboard

Sign in to the [AWS Console](https://aws.amazon.com/console/) and open URL https://console.aws.amazon.com/cloudwatch/home?#dashboards:name=arcgis-server in a web browser.

## Step 7: Create a Staging Site

This step creates a staging ArcGIS Server site that is an exact replica of the primary ArcGIS Server site.

### 7.1 Create and checkout a Git branch for the staging site

Switch back to the codespace browser tab and run the following command:

```bash
git checkout -b staging
```

### 7.2 Update the "site_id" in the config files

Replace the "site_id" property value with "stage" in all the JSON config files in config/aws/arcgis-site-core and config/aws/arcgis-server-linux directories.

### 7.3 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Updated site_id for staging site"
```

```bash
git push origin staging
```

### 7.4 Provision core AWS infrastructure for the staging site

Click on "Actions" tab in the repository, refresh the web page, select "site-core-aws" workflow on the left sidebar, click "Run workflow" on the right, select "staging" branch in "Use workflow from" dropdown list, and click "Run workflow" button.

### 7.5 Build AMI for the staging ArcGIS Server deployment

Click on "Actions" tab in the repository, select "server-linux-aws-image" workflow on the left sidebar, click "Run workflow" on the right, select "staging" branch in "Use workflow from" dropdown list, and click "Run workflow" button.

| ![Run server-linux-aws-image workflow](images/getting-started/run-server-linux-aws-image-staging.png "Run server-linux-aws-image workflow")
|-|

### 7.6 Provision AWS Resources for the staging ArcGIS Server deployment

Run "server-linux-aws-infrastructure" workflow with "staging" branch.

### 7.7 Configure the staging ArcGIS Server deployment

Run "server-linux-aws-application" workflow with "staging" branch.

### 7.7 Restore the staging ArcGIS Server deployment from backup

Run "server-linux-aws-restore" workflow with "staging" branch to restore the staging ArcGIS Server deployment from the backup.

## Step 8: Patch the staging ArcGIS Server deployment

This step installs all the available patches for ArcGIS Server 11.4 in the staging deployment's EC2 instances.

### 8.1 Update application.tfvars.json file

Open config/aws/arcgis-server-linux/application.tfvars.json file in the editor and update the following properties:

* Change "is_upgrade" value to `true`.
* Change "arcgis_server_patches" array to `["ArcGIS-114-S-*-Patch-linux.tar"]`.

### 8.2 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Install ArcGIS Server 11.4 patches"
```

```bash
git push origin staging
```

### 8.3 Update the staging ArcGIS Server deployment

Run "server-linux-aws-application" workflow  with "staging" branch.

### 8.4 Confirm that the patches are installed

List the EC2 instances of the staging deployment:

```bash
aws ec2 describe-instances --filters "Name=tag:ArcGISSiteId,Values=stage" --query "Reservations[*].Instances[*].{Instance:InstanceId,Name:Tags[?Key=='Name']|[0].Value}"
```

Output:

```json
[
    [
        {
            "Instance": "i-01234567890abcdef",
            "Name": "stage/server/node"
        }
    ],
    [
        {
            "Instance": "i-01234567890abcde0",
            "Name": "stage/server/primary"
        }
    ]
]
```

Start an SSH session with any of the EC2 instances using Session Manager:

```bash
aws ssm start-session --target <instance-id>
```

Output:

```text
Starting session with SessionId: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

List the installed ArcGIS Server patches:

```bash
sudo su arcgis
```

```bash
cd /opt/arcgis/server/tools/patchnotification
```

```bash
./patchnotification -c
```

Output:

```text
Unable to access display.  Switching to console mode.
================================================================================
                      ArcGIS Enterprise Patch Notification
================================================================================

Installed Components

    ArcGIS Server                                 11.4

================================================================================

Available Updates

 ArcGIS Server
    (no updates available)

================================================================================

Installed Patches
    - ArcGIS Server 11.4 Offline Utility Network Patch 1
      Installed: 12/26/24, 6:37 PM

    - ArcGIS Server 11.4 Feature Service Shared Templates Patch
      Installed: 12/24/24, 12:35 AM


================================================================================
To browse a full list of Esri patches and service packs, visit the Esri Support site:
http://support.esri.com/Downloads
```

## Step 9: Clean Up

This step destroys the AWS resources created by the walkthrough.

### 9.1 Destroy the staging deployment

Run "server-linux-aws-destroy" workflow with "stage" branch.

### 9.2 Destroy the main deployment

Run "server-linux-aws-destroy" workflow with "main" branch.

### 9.3 Destroy the core AWS infrastructure

Run "site-core-aws-destroy" workflow with "stage" branch.
Run "site-core-aws-destroy" workflow with "main" branch.

### 9.4 Delete the IAM user, policies, and S3 bucket

Detach the IAM policies, delete the access key, and delete the user:

```bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseApplication --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseDestroy --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseImage --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCore --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCoreDestroy --user-name gitops-demo
```

```bash
aws iam detach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend --user-name gitops-demo
```

```bash
aws iam delete-access-key --user-name gitops-demo --access-key-id <access key ID>
```

```bash
aws iam delete-user --user-name gitops-demo
```

Delete the IAM policies:

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseApplication
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseDestroy
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseImage
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCore
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCoreDestroy
```

Delete the Terraform backend S3 bucket:

```bash
aws s3 rm s3://<bucket name> --recursive
```

```bash
aws s3api delete-bucket --bucket <bucket name>
```

List the AMIs of the site.

```bash
aws ec2 describe-images --filters "Name=tag:ArcGISSiteId,Values=arcgis" --query 'Images[*].{ImageId:ImageId, Name:Name}' --output text
```

Output:

```text
ami-0e273f4e36c0dfc9c   arcgis-server-11.4-rhel8-202412240027
ami-092804e0f05f7e003   arcgis-server-11.4-rhel8-202412231921
```

Deregister the AMIs:

```bash
aws ec2 deregister-image --image-id <value>
```

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.
