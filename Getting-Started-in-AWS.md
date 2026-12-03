This walkthrough will guide you through using GitHub Actions to provision core resources for an ArcGIS Enterprise in Amazon Web Services (AWS) public cloud.

In particular, the walkthrough will:

1. Create private GitHub repository
2. Create IAM user, IAM policies, and S3 bucket for Terraform backend
3. Configure the private GitHub repository settings
4. Provision core AWS resources for the ArcGIS Enterprise

The walkthrough uses [aws/arcgis-enterprise-core](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-core) template.

Duration: about 30 minutes

## Prerequisites

Before you begin, you need to have the following resources and accounts:

* GitHub.com user account
* Access keys of an AWS user with permissions to create IAM users and S3 buckets (IAMFullAccess and AmazonS3FullAccess policies)
* ArcGIS Online user account to download ArcGIS Enterprise installation media from [MyEsri](https://my.esri.com)
* (For Kubernetes platform) Docker Hub account that has access to private repositories with ArcGIS Enterprise on Kubernetes container images
* Domain name for the ArcGIS Enterprise
* SSL/TLS certificate for the domain name

## Step 1: Create Private GitHub Repository

This step creates new private GitHub repository for ArcGIS Enterprise from the template repository.

### 1.1 Log in to the GitHub.com account

Open [GitHub.com](https://github.com) URL in a web browser and log in to your GitHub.com account.

### 1.2 Create new private repository from template

Open https://github.com/esri/arcgis-gitops URL in a web browser, click on `Use this template` green button, and select "Create a new repository" from the dropdown menu.

Select the repository owner, enter "gitops-demo" as repository name and "Getting started with ArcGIS GitOps" as description, change the visibility to "Private", and click "Create repository" button.

| ![Create repository](images/getting-started-aws/create-repository.png "Create repository")
|-|

## Step 2: Create IAM User, IAM policies, and S3 Bucket for Terraform Backend

This step installs AWS CLI in a GitHub codespace workspace and uses it to create an IAM user and a private S3 bucket for Terraform backend that will be used by the GitHub Actions workflows.

### 2.1 Create a codespace workspace in the new repository

In the new repository, click the green `<> Code` button, switch the tab to "Codespaces",  and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

| ![Create codespace](images/getting-started-aws/create-codespace.png "Create codespace")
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

### 2.3 Configure the AWS CLI

Run the following commands and enter the AWS account administrator's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

### 2.4 Create gitops-demo IAM user for the workflows

Create gitops-demo IAM user for the GitHub Actions workflows. The user will be used by the workflows to create and manage AWS resources.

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

### 2.5 Create access keys for gitops-demo IAM user

Run the following command in the codespace to create access keys for the gitops-demo IAM user. The access keys will be used by the workflows to authenticate with AWS.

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

### 2.6 Create an S3 bucket for Terraform backend

Create a private S3 bucket for Terraform backend. The bucket will be used by the workflows to store Terraform state files.

Run the following command replacing `<bucket name>` with a globally unique name and `<region ID>` with the AWS region ID:

```bash
aws s3api create-bucket --acl private --bucket <bucket name> --create-bucket-configuration LocationConstraint=<region ID>
```

> Note: omit `LocationConstraint` when creating the bucket in `us-east-1`.

Output:

```json
{
    "Location": "<bucket name>.s3.amazonaws.com/"
}
```

### 2.7 Create IAM policies for the workflows

In the codespace, use create-iam-policies.sh script to create IAM policies for each of the JSON files in `aws/iam-policies` directory of the repository.

Change the current directory:

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

Add execution permission to the scripts in the directory:

```bash
chmod +x *.sh
```

Run create-iam-policies script:

```bash
./create-iam-policies.sh
```

### 2.8 Attach the policies to the IAM user

Run the following commands to attach policies TerraformBackend, ArcGISEnterpriseCore, and ArcGISEnterpriseK8sCluster required for running the workflows used by this walkthrough to gitops-demo IAM user:

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseCore --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseK8sCluster --user-name gitops-demo
```

### 2.9: Create EC2 key pair

Create an EC2 key pair to be used by the workflows to create EC2 instances. The key pair will be used to connect to the EC2 instances using Remote Desktop or SSH.

> The key pair is not required to connect to the EC2 instances using SSM Session Manager.

Run the following command in the codespace replacing `<key name>` with the name of the key pair:

```bash
mkdir -p ~/.ssh
aws ec2 create-key-pair --key-name <key name> --query 'KeyMaterial' --output text > ~/.ssh/<key name>.pem
```

## Step 3: Configure GitHub Repository Settings

This step configures and validates secrets and variables in the repository settings used by the workflows to retrieve AWS and ArcGIS Online credentials and other properties.

### 3.1 Configure secrets and variables for GitHub Actions in the repository settings

Open the new repository settings by clicking on the `Settings` tab in the repository, then click on "Secrets and Variables" menu item from "Security" section of the left sidebar, and select "Actions" from the dropdown menu.

* Click on "New repository secret" button, enter `AWS_ACCESS_KEY_ID` into the "Name" field, enter the gitops-demo user's AWS access key ID into the "Value" field, and click "Add secret" button.
* Add `AWS_SECRET_ACCESS_KEY` secret with the gitops-demo user's AWS secret access key.
* Add `ARCGIS_ONLINE_USERNAME` secret with the ArcGIS Online username.
* Add `ARCGIS_ONLINE_PASSWORD` secret with the ArcGIS Online user password.
* Add `ENTERPRISE_ADMIN_EMAIL` secret with the enterprise administrator e-mail address.

For ArcGIS Enterprise on Kubernetes:

* Add `CONTAINER_REGISTRY_USER` secret with Docker Hub user name.
* Add `CONTAINER_REGISTRY_PASSWORD` secret with Docker Hub user password.

Switch the "Secrets"/"Variables" tab to "Variables".

* Click on "New repository variable" button, enter `AWS_DEFAULT_REGION` into the "Name" field, enter the AWS region ID into the "Value" field, and click "Add variable" button.
* Add `TERRAFORM_BACKEND_S3_BUCKET` variable with the name of Terraform backend S3 bucket created at the step 2.6.

| ![Create secrets and variables](images/getting-started-aws/actions-secrets-and-variables.png "Create secrets and variables")
|-|

### 3.2 Validate the AWS and ArcGIS Online credentials

Click on "Actions" tab in the repository, select "validate-settings-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button to run the workflow. Reload the web page and wait until the workflow run is completed. The workflow will succeed if the credentials are valid.

| ![Run validate-settings-aws workflow](images/getting-started-aws/run-validate-settings-aws.png "Run validate-settings-aws workflow")
|-|

## Step 4: Enable and Configure Workflows

This step enables and configures the workflows that provision core AWS resources for an ArcGIS Enterprise deployments.

### 4.1 Enable the required workflows

Switch back to the codespace browser tab and run the following commands to copy the required workflows to `.github/workflows` directory:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r aws/arcgis-enterprise-core/workflows/* .github/workflows/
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

Ensure that the workflows are enabled and available in the repository. You can list the available workflows using the GitHub CLI or by clicking on "Actions" tab in the repository.

Run the following command in the codespace terminal:

```bash
gh workflow list
```

Output:

```text
NAME                                    STATE   ID       
enterprise-automation-chef-aws          active  134673782
enterprise-automation-chef-aws-destroy  active  134673781
enterprise-core-aws                     active  134673784
enterprise-core-aws-destroy             active  134673783
enterprise-ingress-aws                  active  134673784
enterprise-ingress-aws-destroy          active  134673783
enterprise-k8s-cluster-aws              active  134673786
enterprise-k8s-cluster-aws-destroy      active  134673785
validate-settings-aws                   active  134658438
validate-settings-azure                 active  134658439
verify-enterprise-config-aws            active  134673787
verify-enterprise-config-azure          active  134673788
```

> Note: newly pushed workflows may take a short time to appear in GitHub Actions.

### 4.2 Import the SSL/TLS certificate for ArcGIS Enterprise domain name to AWS Certificate Manager

Upload the SSL certificate files to the /workspaces/gitops-demo/config/certificates directory in the workspace.

In the EXPLORER sidebar of the codespace window, click on "config" folder, then right-click on "certificates" folder, and select "Upload..." from the context menu. In the file selector dialog window navigate to the SSL certificate files location, select the certificate, private key and chain files, and click "Open" button to upload the files.

Run the following command in the codespace Terminal replacing arcgis-enterprise.crt, arcgis-enterprise.key, and arcgis-enterprise.ca-bundle by the uploaded file names:

```bash
cd /workspaces/gitops-demo/config/certificates
```

```bash
aws acm import-certificate --certificate fileb://arcgis-enterprise.crt --private-key fileb://arcgis-enterprise.key --certificate-chain fileb://arcgis-enterprise.ca-bundle --tags Key=ArcGISEnterpriseID,Value=arcgis
```

> Replace the ArcGISEnterpriseID tag value `arcgis` with the ArcGIS Enterprise ID used in your deployment if it is different from the default value `arcgis`.

Output:

```json
{
    "CertificateArn": "arn:aws:acm:us-west-2:012345678900:certificate/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

> Alternatively, you can provision the SSL certificate using AWS Certificate Manager.

### 4.3 Update ingress.tfvars.json file

Open config/aws/arcgis-enterprise-core/ingress.tfvars.json file in the editor and update the following properties:

1. Set "ssl_certificate_arn" property to the imported certificate ARN.
2. Set "ingress_fqdn" property to the ArcGIS Enterprise domain name.
3. Commit the changes to the `main` branch and push the branch to GitHub.

## Step 5: Provision Core AWS Resources for the ArcGIS Enterprise

This step runs GitHub Actions workflows to provision core AWS resources for the ArcGIS Enterprise.

### 5.1 Run arcgis-enterprise-core-aws workflow

Run GitHub Actions workflow enterprise-core-aws to create networking, storage, and identity AWS resource shared across multiple deployments of an ArcGIS Enterprise.

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-core-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 5.2 Run enterprise-automation-chef-aws workflow

> This step is not required for ArcGIS Enterprise on Kubernetes deployments.

Run GitHub Actions workflow enterprise-automation-chef-aws to create resources required for ArcGIS Enterprise deployments configuration management using Chef Cookbooks for ArcGIS.

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-automation-chef-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 5.3 Run enterprise-ingress-aws workflow

> This step is not required for ArcGIS Enterprise on Kubernetes deployments.

Run GitHub Actions workflow enterprise-ingress-aws to create and configure an Application Load Balancer for Windows and Linux ArcGIS Enterprise deployments.

After the workflow run is complete, retrieve the DNS name of the load balancer created by the workflow from SSM Parameter Store:

```bash
aws ssm get-parameter --name "/arcgis/arcgis/enterprise-ingress/alb/dns-name" --query "Parameter.Value" --output text
```

> Use "/arcgis/<enterprise_id>/enterprise-ingress/alb/dns-name" parameter name if your ArcGIS Enterprise ID is different from the default value `arcgis`.

Create a CNAME record for the load balancer DNS name in the DNS server of the base ArcGIS Enterprise domain.

> Note: check for an existing CNAME before replacing it, to avoid disrupting or redirecting a live deployment.

### 5.4 Run enterprise-k8s-cluster-aws workflow

> This step is not required for ArcGIS Enterprise on Windows and Linux deployments.

Run GitHub Actions workflow enterprise-k8s-cluster-aws to deploy an Amazon EKS cluster that meets the ArcGIS Enterprise on Kubernetes system requirements.  

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-k8s-cluster-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

| ![arcgis-enterprise-core template workflows](images/getting-started-aws/arcgis-enterprise-core-workflows.png "arcgis-enterprise-core template workflows")
|-|

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.

Next steps:

* [Deploy Base ArcGIS Enterprise on Linux in AWS](Deploy-Base-ArcGIS-Enterprise-on-Linux-in-AWS)
* [Deploy Base ArcGIS Enterprise on Windows in AWS](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-AWS)
* [Deploy Base ArcGIS Enterprise on Kubernetes in AWS](Deploy-ArcGIS-Enterprise-on-Kubernetes-in-AWS)
* [Deploy ArcGIS Server on Linux in AWS](Deploy-ArcGIS-Server-on-Linux-in-AWS)

Follow [Destroy Enterprise in AWS](Destroy-Enterprise-in-AWS) walkthrough to destroy the deployment and clean up the resources created during this walkthrough.
