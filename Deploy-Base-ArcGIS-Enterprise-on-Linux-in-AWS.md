This walkthrough will guide you through the process of initial deployment of a standalone highly available base ArcGIS Enterprise on Red Hat Enterprise Linux operating system in Amazon Web Services (AWS) using GitHub Actions.

The walkthrough uses [aws/arcgis-enterprise-base-linux](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux) template.

Duration: about 2 hours

## Prerequisites

Before you begin this walkthrough:

* A private GitHub repository "gitops-demo" for the site must be created and properly configured.
* The core resources for the ArcGIS Enterprise site must be provisioned in the AWS account.

Refer to the [Create Site Core in AWS](Create-Site-Core-in-AWS) walkthrough for detailed instructions.

You will need the following resources and accounts:

* GitHub.com user account
* Access keys of an AWS user with permissions to create and update IAM users, TLS/SSL certificates, S3 buckets, and SSM parameters (IAMFullAccess, AWSCertificateManagerFullAccess, AmazonS3FullAccess, and AmazonSSMFullAccess AWS managed IAM policies)
* Software authorization files for ArcGIS Server and Portal for ArcGIS 11.4
* Domain name for the ArcGIS Enterprise site
* SSL/TLS certificate for the ArcGIS Enterprise site domain name

## Step 1: Create and Configure a Codespace Workspace

This step creates a codespace workspace in the "gitops-demo" repository, installs AWS CLI v2, and configures it with the AWS account access keys.

### 1.1 Log in to GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser, log in to your GitHub.com account, and select "gitops-demo" private repository form the "Your repositories" list.

### 1.2 Create a codespace workspace in the new repository

In the "gitops-demo" repository, click the green "Code" button, switch to the "Codespaces" tab, and click the "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/arcgis-enterprise-base-linux-aws/create-codespace.png "Create codespace")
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

### 1.4 Install the Session Manager plugin for the AWS CLI

Run the following commands in the codespace terminal:

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"
```

```bash
sudo dpkg -i session-manager-plugin.deb
```

### 1.5 Configure the AWS CLI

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
cp -r aws/arcgis-enterprise-base-linux/workflows/* .github/workflows/
```

```bash
git add --all
```

```bash
git commit -m "Enable arcgis-enterprise-base-linux workflows"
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
NAME                                 STATE   ID       
enterprise-base-linux-application    active  134673774
enterprise-base-linux-backup         active  134673775
enterprise-base-linux-destroy        active  134673776
enterprise-base-linux-image          active  134673777
enterprise-base-linux-infrastructure active  134673778
enterprise-base-linux-restore        active  134673779
enterprise-base-linux-test           active  134673780
site-automation-chef-aws-destroy     active  134673781
site-automation-chef-aws             active  134673782
site-core-aws-destroy                active  134673783
site-core-aws                        active  134673784
site-k8s-cluster-aws-destroy         active  134673785
site-k8s-cluster-aws                 active  134673786
validate-settings-aws                active  134658438
validate-settings-azure              active  134658439
```

### 2.3 Attach the policies to the IAM user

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

Update config/aws/arcgis-enterprise-base-linux/image.vars.json config file to specify the ArcGIS Enterprise version and patches to be installed.

In EXPLORER sidebar of the codespace window, click on "config" folder, then on "aws" subfolder, and then on "arcgis-enterprise-base-linux" subfolder. Double-click on "image.vars.json" file to open it in the editor.

Change "arcgis_version" value to "11.4".

### 3.2 Import the SSL/TLS certificate for ArcGIS Enterprise site domain name to AWS Certificate Manager

Upload the SSL certificate files to the /workspaces/gitops-demo/config/certificates directory in the workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "certificates" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the SSL certificate files location, select the certificate, private key and chain files, and click "Open" button to upload the files.

Run the following command in the codespace Terminal replacing arcgis-enterprise.crt, arcgis-enterprise.key, and arcgis-enterprise.ca-bundle by the uploaded file names:

```bash
cd /workspaces/gitops-demo/config/certificates
```

```bash
aws acm import-certificate --certificate fileb://arcgis-enterprise.crt --private-key fileb://arcgis-enterprise.key --certificate-chain fileb://arcgis-enterprise.ca-bundle --tags Key=ArcGISSiteId,Value=arcgis
```

Output:

```json
{
    "CertificateArn": "arn:aws:acm:us-west-2:012345678900:certificate/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

> Alternatively, you can provision the SSL certificate using AWS Certificate Manager.

### 3.3 Update infrastructure.tfvars.json file

Open config/aws/arcgis-enterprise-base-linux/infrastructure.tfvars.json file in the editor and update the following properties:

* Replace the "deployment_fqdn" property value by the base ArcGIS Enterprise deployment fully qualified domain name.
* Replace the "ssl_certificate_arn" property value by the imported SSL certificate ARN.

### 3.4 Update application.tfvars.json file

Upload the ArcGIS Server and Portal for ArcGIS 11.4 authorization files to the "/workspaces/gitops-demo/config/authorization/11.4" directory in the codespace workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "authorization" folder, select "New Folder..." from the context menu, and enter "11.4" as the folder name. Right-click on the new "11.4" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the authorization files location, select the files, and click "Open" button to upload the files to the workspace.

Open config/aws/arcgis-enterprise-base-linux/application.tfvars.json file in the editor and update the following properties:

* Change "arcgis_version" value to "11.4".
* Replace "portal_authorization_file_path" property to the uploaded authorization file paths `"~/config/authorization/11.4/<portal authorization file name>"`.
* Replace "server_authorization_file_path" property to the uploaded authorization file paths `"~/config/authorization/11.4/<server authorization file name>"`.
* Replace "deployment_fqdn" property to the ArcGIS Enterprise deployment fully qualified domain name.
* Replace "admin_username", "admin_password", "admin_full_name", "admin_description", "admin_email", "security_question", and "security_question_answer" to the initial ArcGIS Enterprise administrator account properties.

> The workflows link '~/config/' paths to the repository's 'config/' directory.

### 3.5 Update backup.tfvars.json and restore.tfvars.json files

Update the "admin_username" and "admin_password" properties in backup.tfvars.json and restore.tfvars.json files to match the ArcGIS Enterprise administrator account properties specified in application.tfvars.json file.

### 3.6 Update site-index.json file

Replace the "deployments" property value in config/aws/site-index.json file by `["arcgis-enterprise-base-linux"]`.

### 3.7 Commit and push the changes to the repository

```bash
git add --all
```

```bash
git commit -m "Update arcgis-enterprise-base-linux config"
```

```bash
git push origin main
```

### 3.8 Verify the configuration files

Run "verify-site-config-aws" workflow to verify the site configuration.

Click on "Actions" tab in the repository, select "verify-site-config-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 4: Deploy Base ArcGIS Enterprise

This step runs the workflows [build base ArcGIS Enterprise AMI](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/image), [provision AWS resources for the deployment](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/infrastructure), [configure base ArcGIS Enterprise](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/application), test and [backup](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/backup) the deployment.

### 4.1 Build base ArcGIS Enterprise AMI

Run "enterprise-base-linux-image" workflow that creates EC2 AMI for the base ArcGIS Enterprise deployment.

Wait for the workflow run to complete.

### 4.2 Provision AWS Resources for the base ArcGIS Enterprise deployment

Run "enterprise-base-linux-infrastructure" workflow that creates AWS resources for the base ArcGIS Enterprise deployment.

After the workflow run is complete, retrieve the DNS name of the load balancer created by the workflow from SSM Parameter Store:

```bash
aws ssm get-parameter --name "/arcgis/arcgis/enterprise-base-linux/alb/dns-name" --query "Parameter.Value" --output text
```

Create a CNAME record for the load balancer DNS name in the DNS server managing the base ArcGIS Enterprise domain name.

### 4.3 Configure the base ArcGIS Enterprise deployment

Run "enterprise-base-linux-application" workflow to configure the base ArcGIS Enterprise deployment.

After the workflow run is complete, the base ArcGIS Enterprise deployment will be accessible at `https://<deployment FQDN>/portal`.

### 4.4 Test the deployment

Run "enterprise-base-linux-test" workflow.

### Apply workaround for BUG-000171297

The Web GIS Disaster Recovery (WebGISDR) tool used by "enterprise-base-linux-backup" and "enterprise-base-linux-backup" workflow fails to run with Portal for ArcGIS 11.4 when storing the backup in an S3 bucket. See [BUG-000171297](https://support.esri.com/en-us/bug/the-web-gis-disaster-recovery-webgisdr-tool-fails-to-ru-bug-000171297) for details.

Before using these workflows, you need to copy the azure-storage-file-datalake.jar file from the Portal for ArcGIS framework\lib directory into the tools\webgisdr\lib directory on the primary EC2 instance of the deployment.

List the EC2 instances of the deployment:

```bash
aws ec2 describe-instances --filters "Name=tag:ArcGISSiteId,Values=arcgis"  --filters "Name=tag:ArcGISDeploymentId,Values=enterprise-base-linux"--query "Reservations[*].Instances[*].{Instance:InstanceId,Name:Tags[?Key=='Name']|[0].Value}"
```

Start an SSH session with the "arcgis/enterprise-base-linux/primary" EC2 instance using Session Manager:

```bash
aws ssm start-session --target <instance-id>
```

Output:

```text
Starting session with SessionId: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Copy the azure-storage-file-datalake.jar file from the Portal for ArcGIS framework\lib directory into the tools\webgisdr\lib directory.

```bash
cp /opt/arcgis/portal/framework/lib/azure-storage-file-datalake.jar /opt/arcgis/portal/tools/webgisdr/lib
```

### 4.5 Backup the deployment

List the EC2 instances of the staging deployment:



Run "enterprise-base-linux-backup" workflow.

### 4.6 Open the deployment's CloudWatch dashboard

Sign in to the [AWS Console](https://aws.amazon.com/console/) and open the URL https://console.aws.amazon.com/cloudwatch/home?#dashboards:name=arcgis-enterprise-base-linux in a web browser.

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.
