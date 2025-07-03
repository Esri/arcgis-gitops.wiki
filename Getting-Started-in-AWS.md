This walkthrough will guide you through using GitHub Actions to provision core resources for an ArcGIS Enterprise site in Amazon Web Services (AWS) public cloud.

In particular, the walkthrough will:

1. Create a private GitHub repository for the site
2. Create IAM user, IAM policies, and S3 bucket for Terraform backend
3. Configure the private GitHub repository settings
4. Provision core AWS resources for the site

The walkthrough uses [aws/arcgis-site-core](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-site-core) template.

Duration: about 30 minutes

## Prerequisites

Before you begin, you need to have the following resources and accounts:

* GitHub.com user account
* Access keys of an AWS user with permissions to create IAM users and S3 buckets (IAMFullAccess and AmazonS3FullAccess policies)
* (For Windows and Linux platforms) ArcGIS Online user account to download ArcGIS Enterprise installation media from [MyEsri](https://my.esri.com)
* (For Kubernetes platform) Docker Hub account that has access to private repositories with ArcGIS Enterprise on Kubernetes container images

## Step 1: Create Private GitHub Repository

This step creates new private GitHub repository for ArcGIS Enterprise site from the template repository.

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

In the new repository, click the green "Code" button, switch the tab to "Codespaces",  and click the "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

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

Run the following command to create access keys for the gitops-demo IAM user. The access keys will be used by the workflows to authenticate with AWS.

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

Output:

```json
{
    "Location": "<bucket name>.s3.amazonaws.com/"
}
```

### 2.7 Create IAM policies for the workflows

Run the following commands to create IAM policies using each of the JSON files in `aws/iam-policies` directory of the repository.

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

```bash
aws iam create-policy --policy-name TerraformBackend --policy-document file://TerraformBackend.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for Terraform S3 backend"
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
aws iam create-policy --policy-name ArcGISEnterpriseK8s --policy-document file://ArcGISEnterpriseK8s.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for ArcGIS Enterprise on Kubernetes workflows"
```

```bash
aws iam create-policy --policy-name ArcGISSiteCore --policy-document file://ArcGISSiteCore.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-core-aws workflow"
```

```bash
aws iam create-policy --policy-name ArcGISSiteCoreDestroy --policy-document file://ArcGISSiteCoreDestroy.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-core-aws-destroy workflow" 
```

```bash
aws iam create-policy --policy-name ArcGISSiteK8sCluster --policy-document file://ArcGISSiteK8sCluster.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-k8s-cluster-aws workflow"
```

```bash
aws iam create-policy --policy-name ArcGISSiteK8sClusterDestroy --policy-document file://ArcGISSiteK8sClusterDestroy.json --tags Key=ArcGISSiteId,Value=arcgis --description "The policy for site-k8s-cluster-aws-destroy workflow"
```

> Though not all the policies are required for this walkthrough, they will be used by other walkthroughs.

### 2.8 Attach the policies to the IAM user

Run the following commands to attach policies TerraformBackend, ArcGISSiteCore, and ArcGISSiteK8sCluster required for running the workflows used by this walkthrough to gitops-demo IAM user.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCore --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteK8sCluster --user-name gitops-demo
```

### Step 2.9: Create EC2 key pair

Create an EC2 key pair to be used by the workflows to create EC2 instances. The key pair will be used to connect to the EC2 instances using Remote Desktop or SSH.

> Note that the key pair is not required to connect to the EC2 instances using SSM Session Manager.

Run the following command replacing `<key name>` with the name of the key pair:

```bash
aws ec2 create-key-pair --key-name <key name> --query 'KeyMaterial' --output text > /workspaces/gitops-demo/aws/config/certificates/<key name>.pem
```

## Step 3: Configure GitHub Repository Settings

This step configures and validates secrets and variables in the repository settings used by the workflows to retrieve AWS and ArcGIS Online credentials and other properties.

### 3.1 Configure secrets and variables for GitHub Actions in the repository settings

Open the new repository settings by clicking on the `Settings` tab in the repository, then click on "Secrets and Variables" menu item from "Security" section of the left sidebar, and select "Actions" from the dropdown menu.

* Click on "New repository secret" button, enter `AWS_ACCESS_KEY_ID` into the "Name" field, enter the gitops-demo user's AWS access key ID into the "Value" field, and click "Add secret" button.
* Add `AWS_SECRET_ACCESS_KEY` secret with the gitops-demo user's AWS secret access key.
* Add `ARCGIS_ONLINE_USERNAME` secret with the ArcGIS Online username.
* Add `ARCGIS_ONLINE_PASSWORD` secret with the ArcGIS Online user password.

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

## Step 4: Provision Core AWS Resources for the Site

This step runs "site-core-aws" workflow to provision the core AWS resources for an ArcGIS Enterprise site.

### 4.1 Enable the required workflows

Switch back to the codespace browser tab and run the following commands to copy the required workflows to `.github/workflows` directory:

```bash
cd /workspaces/gitops-demo
```

```bash
cp -r aws/arcgis-site-core/workflows/* .github/workflows/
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

Ensure that the workflows are enabled and available in the repository. You can list the available workflows using the GitHub CLI or by clicking on "Actions" tab in the repository.

Run the following command in the codespace terminal:

```bash
gh workflow list
```

Output:

```text
NAME                              STATE   ID       
site-automation-chef-aws-destroy  active  134673781
site-automation-chef-aws          active  134673782
site-core-aws-destroy             active  134673783
site-core-aws                     active  134673784
site-k8s-cluster-aws-destroy      active  134673785
site-k8s-cluster-aws              active  134673786
validate-settings-aws             active  134658438
validate-settings-azure           active  134658439
```

### 4.3 Run site-core-aws workflow

Run GitHub Actions workflow site-core-aws to create networking, storage, and identity AWS resource shared across multiple deployments of an ArcGIS Enterprise site.

Click on "Actions" tab in the repository, refresh the web page, select "site-core-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 4.4 Run site-automation-chef-aws workflow

Run GitHub Actions workflow site-automation-chef-aws to create resources required for ArcGIS Enterprise deployments configuration management using Chef Cookbooks for ArcGIS.

Click on "Actions" tab in the repository, refresh the web page, select "site-automation-chef-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

> This step is not required for AcrGIS Enterprise on Kubernetes deployments.

### 4.5 Run site-k8s-cluster-aws workflow

Run GitHub Actions workflow site-k8s-cluster-aws to deploy an Amazon EKS cluster that meets the ArcGIS Enterprise on Kubernetes system requirements.  

Click on "Actions" tab in the repository, refresh the web page, select "site-k8s-cluster-aws" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

> This step is not required for ArcGIS Enterprise on Windows and Linux deployments.

| ![arcgis-site-core template workflows](images/getting-started-aws/arcgis-site-core-workflows.png "arcgis-site-core template workflows")
|-|

## Conclusion

The walkthrough demonstrates only the basic capabilities of ArcGIS Automation using GitHub Actions. Check instructions of the templates and workflows for more advanced features and options.

Next steps:

* [Deploy Base ArcGIS Enterprise on Linux in AWS](Deploy-Base-ArcGIS-Enterprise-on-Linux-in-AWS)
* [Deploy Base ArcGIS Enterprise on Windows in AWS](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-AWS)
* [Deploy Base ArcGIS Enterprise on Kubernetes in AWS](Deploy-ArcGIS-Enterprise-on-Kubernetes-in-AWS)
* [Deploy ArcGIS Server on Linux in AWS](Deploy-ArcGIS-Server-on-Linux-in-AWS)

Follow [Destroy Site in AWS](Destroy-Site-in-AWS) walkthrough to destroy the deployment and clean up the resources created during this walkthrough.
