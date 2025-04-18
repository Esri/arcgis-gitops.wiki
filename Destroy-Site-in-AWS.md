This walkthrough will guide you through using GitHub Actions to destroy the resources for an ArcGIS Enterprise site created by [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

In particular, the walkthrough will:

1. Create and configure a codespace workspace in the private GitHub repository
2. Destroy the core AWS resources of the site
3. Delete the IAM user, IAM policies, and S3 bucket for Terraform backend
4. Delete the private GitHub repository of the site

Duration: about 30 minutes

## Prerequisites

Before you begin this walkthrough:

* Destroy the all the deployments in the ArcGIS Enterprise site.

You will need the following resources and accounts:

* GitHub.com user account
* Access keys of an AWS user with permissions to delete IAM users and S3 buckets (IAMFullAccess and AmazonS3FullAccess policies)

## Step 1. Create and configure a codespace workspace

This step will create a codespace workspace in the private GitHub repository and configure it to use AWS CLI to destroy the resources created by [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

### 1.1 Log in to the GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser and log in to your GitHub.com account.

Browse to the private repository "gitops-demo" created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

### 1.2 Create a codespace workspace in the new repository

In the new repository, click the green "Code" button, switch the tab to "Codespaces",  and click the "Create codespace on main" button. The codespace will be created and opened in a new browser tab.

> Note that instead of creating a codespace, you can also reuse the codespace created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough if it is still available. In this case, you can skip this step and go to step 1.4.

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

Run the following commands and enter the AWS account administrator's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

### 1.4 Grant gitops-demo IAM user permissions to destroy the resources

Attach the IAM policies to the gitops-demo IAM user to allow it to destroy the resources created by the GitHub Actions workflows. The required policies ArcGISSiteCoreDestroy and ArcGISSiteK8sClusterDestroy were created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCoreDestroy --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteK8sClusterDestroy --user-name gitops-demo
```

## Step 2. Destroy the Core AWS Resources of the Site

This step will destroy the AWS resources of the site created by [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

### 2.1 Run site-k8s-cluster-aws-destroy workflow

Run GitHub Actions workflow site-k8s-cluster-aws-destroy to destroy the Amazon EKS cluster.  

Click on "Actions" tab in the repository, refresh the web page, select "site-k8s-cluster-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

> This step is not required if the EKS cluster was not created.

### 2.2 Run site-automation-chef-aws-destroy workflow

Run GitHub Actions workflow site-automation-chef-aws-destroy to destroy the AWS resources created by site-automation-chef-aws workflow.  

Click on "Actions" tab in the repository, refresh the web page, select "site-automation-chef-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 2.3 Run site-core-aws-destroy workflow

Run GitHub Actions workflow site-core-aws-destroy to destroy the AWS resources created by site-core-aws workflow.  

Click on "Actions" tab in the repository, refresh the web page, select "site-core-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 3. Delete the IAM User, IAM policies, and S3 Bucket for Terraform Backend

This step will delete the IAM user, IAM policies, and S3 bucket for Terraform backend created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

### 3.1 Delete the IAM user

Delete the IAM user gitops-demo created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

First, attempting access keys and policies attached to the user.

List policies attached to gitops-demo user:

```bash
aws iam list-attached-user-policies --user-name gitops-demo
```

Detach all the listed IAM policies from gitops-demo user:

```bash
aws iam detach-user-policy --policy-arn <policy arn> --user-name gitops-demo
```

List the access keys of gitops-demo user:

```bash
aws iam list-access-keys --user-name gitops-demo
```

Delete the access keys of gitops-demo user:

```bash
aws iam delete-access-key --user-name gitops-demo --access-key-id <access key id>
```

Delete the IAM user:

```bash
aws iam delete-user --user-name gitops-demo
```

### 3.2 Delete the IAM policies

Delete the IAM policies when the primary site is deleted.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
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
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseInfrastructure
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseK8s"
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteK8sClusterDestroy
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteK8sCluster
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCoreDestroy
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISSiteCore
```

```bash
aws iam delete-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/TerraformBackend
```

## 3.3 Delete the S3 bucket of Terraform backend

Retrieve the S3 bucket name from `TERRAFORM_BACKEND_S3_BUCKET` GitHub Actions variable in the private repository settings.

Delete all objects from the S3 bucket:

```bash
aws s3 rm s3://<bucket name> --recursive
```

Delete the S3 bucket:

```bash
aws s3api delete-bucket --bucket <bucket name> --region <your-region>
```

## Step 4. Delete the private GitHub repository of the site

This step deletes the private GitHub repository "gitops-demo" in your GitHub account created in [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.

### 4.1 Delete the private GitHub repository

In the private repository "Settings" tab, click on the "Delete this repository" button, and confirm the deletion.

## Conclusion

This walkthrough has guided you through using GitHub Actions to destroy the resources for an ArcGIS Enterprise site created by [Getting Started in AWS](Getting-Started-in-AWS.md) walkthrough.
