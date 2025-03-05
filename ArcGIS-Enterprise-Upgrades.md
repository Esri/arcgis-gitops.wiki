> This document is a draft.

Reliable and repeatable upgrades are a key part of managing ArcGIS Enterprise deployments.

The upgrade process for ArcGIS Enterprise is well documented in the [Upgrade ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm).

This document describes the upgrade procedure for base ArcGIS Enterprise site on AWS deployed using arcgis-enterprise-base-linux and arcgis-enterprise-base-windows templates.

## Upgrade Considerations

Upgrading ArcGIS Enterprise is a complex process that may involve updating or modifying core infrastructure components, such as networking, configuration management software, deployment infrastructure, operating systems, and third-party software, in addition to the ArcGIS Enterprise software itself. Even if these upgrades are not strictly necessary, it is advisable to keep all software and infrastructure up to date.

This guide covers scenarios where the original deployment was created using an earlier version of the arcgis-enterprise-base-linux or arcgis-enterprise-base-windows templates.

Each release of the templates supports a range of ArcGIS Enterprise versions, which are listed in the README file of the templates. An upgrade is supported by a template if both the current and target versions are supported by the template release.

> If the deployment was not created using the templates, migration to the GitOps templates is also possible if certain settings of the original deployment match those used by the templates (see [settings that must match between environments](https://enterprise.arcgis.com/en/portal/latest/administer/linux/overview-backup-restore-web-gis.htm#ESRI_SECTION1_725C61114E944C719484098ED0C80DC0)), that allows using WebGISDR tool to transfer data between the deployments.

> New deployments created using the latest version of the templates with default settings also may introduce changes in infrastructure and application configuration that do not match those of the original deployment. However, the new templates should provide an option to keep backward compatibility with the original deployment settings for the ArcGIS Enterprise versions supported by the templates.

![Upgrade sequence](images/upgrades/upgrade-sequence.png "Upgrade sequence")

## 1. Test Disaster Recovery Plan

A reliable upgrade process requires a working Business Continuity/Disaster Recovery (BC/DR) plan.

Follow Backups and Disaster Recovery procedures for [Linux](https://github.com/Esri/arcgis-gitops/blob/main/aws/arcgis-enterprise-base-linux/README.md#backups-and-disaster-recovery) and [Windows](https://github.com/Esri/arcgis-gitops/blob/main/aws/arcgis-enterprise-base-windows/README.md#backups-and-disaster-recovery) deployments defined by the templates.

## 2. Create an Upgrade Branch

The standby upgrade deployment is a replica of the primary deployment that will be upgraded to the target ArcGIS Enterprise version. The upgrade deployment should be created using the latest stable version of the arcgis-enterprise-base-linux or arcgis-enterprise-base-windows templates from [arcgis-gitops](https://github.com/Esri/arcgis-gitops) repository.

This guide assumes that the primary deployment matches the latest commit on the main branch of the site's repository.

### 2.1 Clone the site's repository

Login to GitHub and clone the private sites's repository. Replace "MyOrg" and "MySite" with the actual GitHub organization and repository names.

```bash
git clone git@github.com:MyOrg/MySite.git
```

```bash
cd MySite
```

Create a backup branch (for example "arcgis-11.3") from the main branch.

```bash
git branch <backup-branch>
```

Push the backup branch to the repository.

```bash
git push origin <backup-branch>
```

### 2.2 Create and checkout the upgrade branch

Add the arcgis-gitops repository as "upstream" remote.

```bash
git remote add upstream https://github.com/Esri/arcgis-gitops.git
```

```bash
git fetch upstream
```

Replace `<release branch>` by the arcgis-gitops repository's release branch name (for example `v0.2.0`) and run the following commands to checkout the release branch.

```bash
git checkout <release branch>
```

Push the release branch to the site's repository.

```bash
git push origin <release branch>
```

Create an upgrade brunch and push it to the site's repository.

```bash
git checkout -b <upgrade branch>
```

```bash
git push origin <upgrade branch>
```
### 2.3 Merge configuration from the main branch into the upgrade branch

Enable the workflows and update the deployment configuration to match the primary deployment settings.

Create "config-update" branch to merge the configuration from the primary deployment into the upgrade branch leveraging the GitHub merge tool.

```bash
git checkout -b config-update
```

Enable the workflows in the upgrade branch by copying the workflow files.

```bash
cp -r aws/arcgis-site-core/workflows/* .github/workflows/
```

```bash
cp -r aws/arcgis-enterprise-base-windows/workflows/* .github/workflows/
```

or for Linux:

```bash
cp -r aws/arcgis-enterprise-base-linux/workflows/* .github/workflows/
```

> If the workflows were modified/customized, the relevant changes also must be merged into the upgrade branch. In particular, check the scheduled workflows that may require changes in the schedule settings.

Copy the configuration and authorization files from the main branch to the config update branch.

```bash
git checkout main config/aws/arcgis-site-core/
```

```bash
git checkout main config/authorization
```

```bash
git checkout main config/aws/arcgis-enterprise-base-windows/
```

or for Linux:

```bash
git checkout main config/aws/arcgis-enterprise-base-linux/
```

Change "deployment_id" in all the JSON config files to a new deployment id, for example `arcgis-enterprise-114`.

> If the templates were modified/customized, the relevant changes also must be merged into the upgrade branch.

Commit and push the changes to the config-update branch.

```bash
git add --all
```

```bash
git commit -m "Update deployment configuration"
```

```bash
git push origin config-update
```

Create a pull request to merge the configuration changes to the upgrade branch.

```bash
gh pr create --base <upgrade branch> --head config-update --title "Update deployment configuration" --body "Update deployment configuration to match the original deployment"
```

Review the changes and merge the pull request.

## 3. Update the core AWS resource and the Chef automation resources

New versions of the arcgis-enterprise-base-linux and arcgis-enterprise-base-windows templates may require changes in the IAM policies, core AWS resources, and Chef automation resources.

> To make sure that the workflow runs do not destroy any critical resources, first run the workflows with terraform_command set to "plan" and check the the logs for the changes that will be performed when terraform_command is set to "apply".

> The the updates can be rolled back by running "site-core-aws" and "site-automation-chef-aws" workflows with the main branch.

### 3.1 Update the IAM policies

Compare the IAM policies in the upgrade branch with policies in the AWS account and update the policies if required.

### 3.2 Update the core AWS resources

Run "site-core-aws" workflow with the upgrade branch to update the core AWS resources such as VPC, subnets, security groups, and IAM roles.

### 3.3 Update the Chef automation resources

Run "site-automation-chef-aws" workflow with the upgrade branch to update Chef automation resources such as Chef Cookbooks for ArcGIS and CINC client.

## 4. Create Standby Upgrade Deployment

Create a new upgrade deployment using the upgrade branch.

This step runs the workflows to [build AMIs](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/image), [provision AWS resources](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/infrastructure), and [configure applications](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/application) of the upgrade deployment.

### 4.1 Build AMI

Run "enterprise-base-linux-aws-image" workflow with the upgrade branch to create EC2 AMIs for the upgrade deployment.

### 4.2 Provision AWS Resources

Run "enterprise-base-linux-aws-infrastructure" workflow with the upgrade branch to provision AWS resources for the upgrade deployment.

### 4.3 Configure Applications

Run "enterprise-base-linux-aws-application" workflow with the upgrade branch to configure the deployment's applications.

## 5. Run full backup and restore

Backup the primary deployment and restore it to the upgrade deployment.

> Base ArcGIS Enterprise deployment disaster recovery relies on WebGISDR tool that may take a long time to complete the backup and restore processes.

### 5.1 Backup the primary deployment

Run "enterprise-base-linux-aws-backup" workflow with the main branch to create a full backup of the primary deployment.

### 5.2 Restore the backup to the upgrade deployment

Run "enterprise-base-linux-aws-restore" workflow with the upgrade branch to restore the backup to the upgrade deployment.

## 6. Upgrade the upgrade deployment

Backup the primary deployment and restore it to the upgrade deployment using incremental backup/restore.

> These steps should be performed during a scheduled maintenance window.

### 6.1 Deactivate the primary deployment

Deactivate the primary deployment to prevent any changes to the data during the upgrade process.

### 6.2 Incremental backup and restore

In the backup.tfvars.json config file in the primary deployment's branch, change "backup_restore_mode" property value to "incremental".

Commit and push the changes to the primary branch.

Run "enterprise-base-linux-aws-backup" workflow with the primary branch to create an incremental backup of the primary deployment.

### 6.3 Restore the incremental backup to the upgrade deployment

In the restore.tfvars.json config file in the upgrade deployment's branch, change "backup_restore_mode" property value to "incremental".

Commit and push the changes to the upgrade branch.

Run "enterprise-base-linux-aws-restore" workflow with the upgrade branch to restore the incremental backup to the upgrade deployment.

### 6.4 Upgrade the upgrade deployment

Add Portal for ArcGIS and ArcGIS Server authorization files for the new ArcGIS Enterprise version to `config/authorization/<ArcGIS version>` directory of the upgrade branch and set "portal_authorization_file_path" and "server_authorization_file_path" properties in application.tfvars.json file to the file paths.

Change "arcgis_version" property in application.tfvars.json file to the new ArcGIS Enterprise version and "is_upgrade" property to `true`.

Optionally, set "arcgis_data_store_patches", "arcgis_portal_patches", "arcgis_server_patches", and "arcgis_web_adaptor_patches" properties in application.tfvars.json file to the lists of patch file names that must be installed with the upgrade.

Commit the changes to the upgrade branch and push the branch to GitHub.

Run "enterprise-base-linux-aws-application" workflow with the upgrade branch to upgrade the applications in the upgrade deployment.

### 6.5 Activate the upgrade deployment

Activate the upgrade deployment to make it the primary deployment.

### 6.6 Reset the main branch

After the upgrade is completed successfully, reset the main branch to the upgrade branch.

Checkout the main branch.

```bash
git checkout main
```

Reset it hard to the upgrade branch.

```bash
git reset --hard <upgrade-branch>
```

Push the branch to the repository.

```bash
git push origin main --force
```

> Note that this will rewrite history of the main branch.

## Conclusion

Upgrading an ArcGIS Enterprise deployment using the GitOps templates involves a series of well-defined steps to ensure a smooth and reliable transition to the new version. By adhering to these steps and performing the upgrade during a scheduled maintenance window, you can achieve a successful upgrade with minimal disruption to your ArcGIS Enterprise deployment.

Always ensure that you have a reliable backup and recovery plan in place before starting the upgrade process.

For further details and troubleshooting, refer to the official [Upgrade ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm) documentation.
