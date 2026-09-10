This walkthrough will guide you through using GitHub Actions to destroy the resources for an ArcGIS Enterprise  created by [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

In particular, the walkthrough will:

1. Create and configure a codespace workspace in the private GitHub repository
2. Destroy the core AWS resources of the enterprise
3. Delete the IAM user, IAM policies, and S3 bucket for Terraform backend
4. Delete the private GitHub repository of the enterprise

Duration: about 30 minutes

## Prerequisites

Before you begin this walkthrough:

* Destroy the all the deployments in the ArcGIS Enterprise enterprise.

You will need the following resources and accounts:

* GitHub.com user account
* Access keys of an administrative AWS user with permissions to delete IAM users and S3 buckets (IAMFullAccess and AmazonS3FullAccess policies)

> Note that "gitops-demo" IAM user used by the GitHub Actions workflows was created and the user's access keys were set in the GitHub Actions secrets of the "gitops-demo" repository by the [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

## Step 1. Create and configure a codespace workspace

This step will create a codespace workspace in the private GitHub repository and configure it to use AWS CLI to destroy the resources created by [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

### 1.1 Log in to the GitHub.com account

Open the [GitHub.com](https://github.com) URL in a web browser and log in to your GitHub.com account.

Browse to the private repository "gitops-demo" created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

### 1.2 Create a codespace workspace in the new repository

In the new repository, click the green `<> Code` button, switch the tab to "Codespaces",  and click the `Create codespace on main` button. The codespace will be created and opened in a new browser tab.

> Instead of creating a codespace, you can also reuse the codespace created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough if it is still available. In this case, you can skip this step and go to step 1.4.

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

Run the following commands and enter the administrative AWS account user's access keys and the default AWS region ID when prompted:

```bash
aws configure
```

### 1.4 Grant gitops-demo IAM user permissions to destroy the resources

Attach the IAM policies to the gitops-demo IAM user to allow it to destroy the resources created by the GitHub Actions workflows. The required policies ArcGISEnterpriseCoreDestroy and ArcGISEnterpriseK8sClusterDestroy were created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseCoreDestroy --user-name gitops-demo
```

```bash
aws iam attach-user-policy --policy-arn arn:aws:iam::$AWS_ACCOUNT_ID:policy/ArcGISEnterpriseK8sClusterDestroy --user-name gitops-demo
```

## Step 2. Destroy the Core AWS Resources of the ArcGIS Enterprise

This step will destroy the AWS resources of the enterprise created by [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

### 2.1 Run enterprise-k8s-cluster-aws-destroy workflow

Run GitHub Actions workflow enterprise-k8s-cluster-aws-destroy to destroy the Amazon EKS cluster.  

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-k8s-cluster-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

> This step is not required if the EKS cluster was not created.

### 2.2 Run enterprise-ingress-aws-destroy workflow

Run GitHub Actions workflow enterprise-ingress-aws-destroy to destroy the AWS resources created by enterprise-ingress-aws workflow.  

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-ingress-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 2.3 Run enterprise-automation-chef-aws-destroy workflow

Run GitHub Actions workflow enterprise-automation-chef-aws-destroy to destroy the AWS resources created by enterprise-automation-chef-aws workflow.  

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-automation-chef-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

### 2.4 Run enterprise-core-aws-destroy workflow

Run GitHub Actions workflow enterprise-core-aws-destroy to destroy the AWS resources created by enterprise-core-aws workflow.  

Click on "Actions" tab in the repository, refresh the web page, select "enterprise-core-aws-destroy" workflow on the left sidebar, click "Run workflow" on the right, and click "Run workflow" button.

## Step 3. Delete the IAM User, IAM policies, and S3 Bucket for Terraform Backend

This step will delete the IAM user, IAM policies, and S3 bucket for Terraform backend created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

### 3.1 Delete the IAM user

Delete the IAM user gitops-demo created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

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

Delete the IAM policies when the primary enterprise is deleted.

```bash
cd /workspaces/gitops-demo/aws/iam-policies
```

Add execution permission to the scripts in the directory:

```bash
chmod +x *.sh
```

Run create-iam-policies script:

```bash
./delete-iam-policies.sh
```

### 3.3 Delete the S3 bucket of Terraform backend

Retrieve the S3 bucket name from `TERRAFORM_BACKEND_S3_BUCKET` GitHub Actions variable in the private repository settings.

Delete all objects from the S3 bucket:

```bash
aws s3 rm s3://<bucket name> --recursive
```

Delete the S3 bucket:

```bash
aws s3api delete-bucket --bucket <bucket name> --region <your-region>
```

## Step 4. Delete the private GitHub repository of the ArcGIS Enterprise

This step deletes the private GitHub repository "gitops-demo" in your GitHub account created in [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.

### 4.1 Delete the private GitHub repository

In the private repository "Settings" tab, click on the "Delete this repository" button, and confirm the deletion.

## Conclusion

This walkthrough has guided you through using GitHub Actions to destroy the resources for an ArcGIS Enterprise created by [Getting Started in AWS](Getting-Started-in-AWS) walkthrough.
