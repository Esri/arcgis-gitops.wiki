This walkthrough will guide you through the process of initial deployment of a standalone highly available ArcGIS Server in Amazon Web Services (AWS) using GitHub Actions.

The walkthrough uses [aws/arcgis-server-linux](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux) template.

Duration: about 1 hour

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the site must be created and properly configured.
* The core resources for the ArcGIS Enterprise site must be provisioned in the AWS account.

Refer to the [Create Site Core in AWS](Create-Site-Core-in-AWS) walkthrough for detailed instructions.

You will need the following resources and accounts:

* GitHub.com user account
* Access keys of an AWS user with permissions to create IAM users and S3 buckets (IAMFullAccess and AmazonS3FullAccess policies)
* Software authorization file for ArcGIS Server 11.4
* Domain name for the ArcGIS Server site
* SSL/TLS certificate for the ArcGIS Server site domain name

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository, installs AWS CLI v2, and configures it with the AWS account access keys.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select "gitops-demo" private repository form the "Your repositories" list.

### 1.2 Create a codespace workspace in the new repository

In the "gitops-demo" repository, click the green "Code" button, switch to the "Codespaces" tab, and click "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/arcgis-server-linux-aws/create-codespace.png "Create codespace")
|-|

> Note that instead of creating a codespace, you can also reuse the codespace created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough if it is still available. In this case, you can skip this step and go to Step 2.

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

Run the following commands and enter the AWS account administrator's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

## Step 2: Enable the Required Workflows

This step copies the required workflows to `.github/workflows` directory, creates IAM policies for the workflows, attaches them to the IAM user, and lists the available workflows in the repository.

### 2.1 Copy the required workflows to `.github/workflows` directory

Switch back to the codespace browser tab and run the following commands:

```bash
cd /workspaces/gitops-demo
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

### 2.2 List the available workflows in the repository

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

### 2.3 Create IAM policies for the workflows and attach them to the IAM user

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseApplication --policy-document file://ArcGISEnterpriseApplication.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for ArcGIS Enterprise applications management workflows"
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseImage --policy-document file://ArcGISEnterpriseImage.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for creating EC2 AMIs for ArcGIS Enterprise deployments"
```

```bash
aws iam create-policy --policy-name ArcGISEnterpriseInfrastructure --policy-document file://ArcGISEnterpriseInfrastructure.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for ArcGIS Enterprise infrastructure management workflows"
```

### 2.4 Attach the policies to the IAM user

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseApplication --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseImage --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure --user-name gitops-demo
```

### 2.5 List the attached policies for the IAM user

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

## Step 3: Update Config Files

This step updates the configuration files used by the workflows.

### 3.1 Update image.vars.json file

Update config/aws/arcgis-server-linux/image.vars.json config file to specify the ArcGIS Server version and patches to be installed.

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

### 3.2 Import the SSL/TLS certificate for ArcGIS Server site domain name to AWS Certificate Manager

Copy the SSL certificate files to the config/certificates directory in the workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "certificates" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the SSL certificate files location, select the certificate, private key and chain files, and click "Open" button to upload the files.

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

### 3.3 Update infrastructure.tfvars.json file

Open config/aws/arcgis-server-linux/infrastructure.tfvars.json file in the editor and update the following properties:

* Set "alb_deployment_id" property to `null`.
* Set "deployment_fqdn" property to the ArcGIS Server deployment fully qualified domain name.
* Replace the "ssl_certificate_arn" property by the imported SSL certificate ARN.

### 3.4 Update application.tfvars.json file

Copy the ArcGIS Server 11.4 authorization file to "11.4" subdirectory of the "config/authorization" directory in the workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "authorization" folder, select "New Folder..." from the context menu, and enter "11.4" as the folder name. Right-click on the new "11.4" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the ArcGIS Server authorization file location, select the file and click "Open" button to upload the file to the workspace.

Open config/aws/arcgis-server-linux/application.tfvars.json file in the editor and update the following properties:

* Change "arcgis_version" value to "11.4".
  
* Replace "server_authorization_file_path" property to the uploaded authorization file paths `"~/config/authorization/11.4/<authorization file name>"`.

* Set "deployment_fqdn" property to the ArcGIS Server deployment fully qualified domain name.

* Set "admin_username", "admin_password", and "admin_email" to the ArcGIS Server administrator account properties.

> The workflows link '~/config/' paths to the repository's '/config/' directory.

### 3.5 Update backup.tfvars.json and restore.tfvars.json files

Update the "admin_username" and "admin_password" properties in backup.tfvars.json and restore.tfvars.json files to match the ArcGIS Server administrator account properties specified in application.tfvars.json file.

### 3.6 Update site-index.json file

Replace the "deployments" property value in config/aws/site-index.json file by `["arcgis-server-linux"]`.

### 3.7 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Update config files"
```

```bash
git push origin main
```

### 3.8 Verify the configuration files

Run "verify-site-config-aws" workflow to verify the site configuration.

Click on "Actions" tab in the repository, select "verify-site-config-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 4: Deploy ArcGIS Server

This step runs the workflows [build ArcGIS Server AMI](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/image), [provision AWS resources for the deployment](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/infrastructure), [configure ArcGIS Server](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/application), test and [backup](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-server-linux/backup) the deployment.

### 4.1 Build ArcGIS Server AMI

Run "server-linux-aws-image" workflow that creates EC2 AMI for the ArcGIS Server deployment.

### 4.2 Provision AWS Resources for the ArcGIS Server deployment

Run "server-linux-aws-infrastructure" workflow that creates AWS resources for ArcGIS Server deployment.

| ![Run server-linux-aws-infrastructure workflow](images/arcgis-server-linux-aws/run-server-linux-aws-infrastructure.png "Run server-linux-aws-infrastructure workflow")
|-|

After the workflow run is complete, retrieve the DNS name of the load balancer created by the workflow from SSM Parameter Store:

```bash
aws ssm get-parameter --name "/arcgis/arcgis/server/alb/dns-name" --query "Parameter.Value" --output text
```

Create a CNAME record for the load balancer DNS name in the DNS server managing the ArcGIS Server domain name.

### 4.3 Configure the ArcGIS Server deployment

Run "server-linux-aws-application" workflow to configure the ArcGIS Server deployment.

The ArcGIS Server deployment will be accessible at the deployment FQDN `https://<deployment FQDN>/arcgis/manager`.

### 4.4 Test the deployment

Run "server-linux-aws-test" workflow.

| ![Workflow runs](images/arcgis-server-linux-aws/server-linux-aws-workflow-runs.png "Workflow runs")
|-|

### 4.5 Backup the deployment

Run "server-linux-aws-backup" workflow.

### 4.6 Open the deployment's CloudWatch dashboard

Sign in to the [AWS Console](https://aws.amazon.com/console/) and open URL https://console.aws.amazon.com/cloudwatch/home?#dashboards:name=arcgis-server in a web browser.

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.
