> This document is a draft.

This document describes the upgrade procedure for base ArcGIS Enterprise site on AWS deployed using arcgis-enterprise-base-linux and arcgis-enterprise-base-windows templates.

## Upgrade Considerations

Upgrading ArcGIS Enterprise is a complex process that may involve updating or modifying core infrastructure components, such as networking, configuration management software, deployment infrastructure, operating systems, and third-party software, in addition to the ArcGIS Enterprise software itself. Even if these upgrades are not strictly necessary, it is advisable to keep all software and infrastructure up to date.

The [upgrade process for ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm) is described in the ArcGIS Enterprise documentation.

This guide covers scenarios where the original deployment was created using an earlier version of the arcgis-enterprise-base-linux or arcgis-enterprise-base-windows GitOps templates. Each release of the templates supports a range of ArcGIS Enterprise versions, which are listed in the README file of the templates. An upgrade is supported by a template if both the current and target versions are supported by the template release.

> If the deployment was not created using the templates, migration to the GitOps templates is also possible if certain settings of the original deployment match those used by the templates (see [settings that must match between environments](https://enterprise.arcgis.com/en/portal/latest/administer/linux/overview-backup-restore-web-gis.htm#ESRI_SECTION1_725C61114E944C719484098ED0C80DC0)), that allows using WebGISDR tool to transfer data between the deployments.

> New deployments created using the latest version of the templates with default settings also may introduce changes in infrastructure and application configuration that do not match those of the original deployment. However, the new templates are expected to provide an option to keep backward compatibility with the original deployment settings for the ArcGIS Enterprise versions supported by the templates.

A reliable upgrade process requires a working Business Continuity/Disaster Recovery (BC/DR) plan. See Backups and Disaster Recovery procedures for [Linux](https://github.com/Esri/arcgis-gitops/blob/main/aws/arcgis-enterprise-base-linux/README.md#backups-and-disaster-recovery) and [Windows](https://github.com/Esri/arcgis-gitops/blob/main/aws/arcgis-enterprise-base-windows/README.md#backups-and-disaster-recovery) deployments recommended for the templates.

## 1. Create Upgrade Branch

The standby upgrade deployment is a replica of the primary deployment that will be upgraded to the target ArcGIS Enterprise version. The upgrade deployment should be created using the latest stable version of the arcgis-enterprise-base-linux or arcgis-enterprise-base-windows templates from [arcgis-gitops](https://github.com/Esri/arcgis-gitops) repository.

This guide assumes that the primary deployment matches the latest commit on the main branch of the site's repository.

### 1.1 Clone the site's repository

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

### 1.2 Create and checkout the upgrade branch

Add the arcgis-gitops repository as "upstream" remote.

```bash
git remote add upstream https://github.com/Esri/arcgis-gitops.git
```

```bash
git fetch upstream
```

Replace `<release branch>` by the arcgis-gitops repository's release branch name (for example `v0.2.0`) and checkout the release branch.

```bash
git checkout <release branch>
```

Push the release branch to the site's repository.

```bash
git push origin <release branch>
```

Create an upgrade branch from the release branch and push it to the site's repository.

```bash
git checkout -b upgrade
```

```bash
git push origin upgrade
```

### 1.3 Merge configuration from the main branch into the upgrade branch

Enable the workflows and update the deployment configuration to match the primary deployment.

Create "config-update" branch to merge the configuration from the primary deployment into the upgrade branch leveraging the GitHub merge tool.

```bash
git checkout -b config-update
```

Enable the workflows by copying the workflow files to `.github/workflows/`.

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

> If the workflows were modified/customized, the relevant changes also must be made in the config-update branch. In particular, check the scheduled workflows that may require changes in the schedule settings.

Copy the configuration and authorization files from the main branch to the config-update branch.

```bash
git checkout main config/
```

Change "deployment_id" in all the JSON config files of the deployment's config directory (config/aws/arcgis-enterprise-base-linux/ or config/aws/arcgis-enterprise-base-windows/) to a new deployment id, for example `arcgis-enterprise-114`.

Change "is_upgrade" property in application.tfvars.json configuration file to `false`. 

> If the templates were modified/customized, the relevant changes also must be merged into the config-update branch.

> Consider upgrading the operating system along with the application upgrades by changing the "os" property in image.vars.json and application.tfvars.json configuration files.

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

Create a pull request to merge the config-update branch to the upgrade branch. Review the changes, merge the pull request, and delete the config-update branch.

## 2. Update the Core AWS Resources and the Chef Automation Resources

New versions of the arcgis-enterprise-base-linux and arcgis-enterprise-base-windows templates may require changes in the IAM policies, the core AWS resources, and the Chef automation resources.

> Note that these updates may affect all deployments in the site, not just the primary base ArcGIS Enterprise deployment.

### 2.1 Update the IAM policies

Compare the IAM policies specified for the new release of the templates with policies in the AWS account. Update the policies if required.

### 2.2 Update the core AWS resources

Run "site-core-aws" workflow with the upgrade branch to update the core AWS resources such as VPC, subnets, and IAM roles.

> To make sure that the workflow runs do not destroy any critical resources, first run the workflows with terraform_command set to "plan" and check the logs for the changes that will be performed when the workflow runs with terraform_command set to "apply".

### 2.3 Update the Chef automation resources

Run "site-automation-chef-aws" workflow with the upgrade branch to update Chef automation resources such as Chef Cookbooks for ArcGIS and CINC client.

## 3. Create Standby Upgrade Deployment

Replicate the primary deployment to a standby upgrade deployment created using the new version of the template.

### 3.1 Build AMI

Run "enterprise-base-windows-aws-image"/"enterprise-base-linux-aws-image" workflow with the upgrade branch to [build EC2 AMIs](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/image) for the standby upgrade deployment.

### 3.2 Provision AWS Resources

Run "enterprise-base-windows-aws-infrastructure"/"enterprise-base-linux-aws-infrastructure" workflow with the upgrade branch to [provision AWS resources](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/infrastructure) for the standby upgrade deployment.

### 3.3 Configure Applications

Run "enterprise-base-windows-aws-application"/"enterprise-base-linux-aws-application" workflow with the upgrade branch to [configure the deployment's applications](https://github.com/Esri/arcgis-gitops/tree/main/aws/arcgis-enterprise-base-linux/application).

### 3.4 Backup the primary deployment

Run "enterprise-base-windows-aws-backup"/"enterprise-base-linux-aws-backup" workflow with the main branch and "backup_restore_mode" workflow input set to "full" to create a full backup of the primary deployment.

### 3.5 Restore the backup to the upgrade deployment

Run "enterprise-base-windows-aws-restore"/"enterprise-base-linux-aws-restore" workflow with the upgrade branch and "backup_restore_mode" workflow input set to "full" to restore the backup to the upgrade deployment.

## 4. Upgrade the Standby Deployment

Upgrade the standby deployment to the target ArcGIS Enterprise version. The upgrade process involves deactivating the primary deployment, creating an incremental backup of the primary deployment, restoring the backup to the upgrade deployment, and running an in-place upgrade in the upgrade deployment.

These steps involve the system downtime and should be performed during a scheduled maintenance window.

![Upgrade sequence](images/upgrades/upgrade-sequence.png "Upgrade sequence")

### 4.1 Deactivate the primary deployment

Deactivate the primary deployment or change it to read-only mode to prevent any changes to the data during the upgrade process.

> During the downtime, consider routing the deployment's domain to a static "Under maintenance" site.

### 4.2 Incremental backup and restore

Run "enterprise-base-windows-aws-backup"/"enterprise-base-linux-aws-backup" workflow with the primary branch and "backup_restore_mode" workflow input set to "incremental" to create an incremental backup of the primary deployment.

### 4.3 Restore the incremental backup to the upgrade deployment

Run "enterprise-base-windows-aws-restore"/"enterprise-base-linux-aws-restore" workflow with the upgrade branch and "backup_restore_mode" workflow input set to "incremental" to restore the incremental backup to the upgrade deployment.

### 4.4 Run in-place upgrade in the standby deployment

Add Portal for ArcGIS and ArcGIS Server authorization files for the new ArcGIS Enterprise version to `config/authorization/<ArcGIS version>` directory of the upgrade branch and set "portal_authorization_file_path" and "server_authorization_file_path" properties in application.tfvars.json file to the file paths.

Change "arcgis_version" property in application.tfvars.json file to the new ArcGIS Enterprise version and "is_upgrade" property to `true`.

Optionally, set "arcgis_data_store_patches", "arcgis_portal_patches", "arcgis_server_patches", and "arcgis_web_adaptor_patches" properties in application.tfvars.json file to the lists of patch file names that must be installed with the upgrade.

Update "arcgis_version" and the "*-patches" properties in image.vars.json to match the values in application.tfvars.json file. Though the image.vars.json file is not used in the upgrade process, it is recommended to keep the values in sync for consistency.

Commit the changes to the upgrade branch and push the branch to GitHub.

Run "enterprise-base-windows-aws-application"/"enterprise-base-linux-aws-application" workflow with the upgrade branch to in-place upgrade the applications in the upgrade deployment to the new ArcGIS Enterprise version.

### 4.5 Activate the upgrade deployment

Activate the upgrade deployment to make it the primary deployment.

## 5. Complete the Upgrade

After the upgrade is completed successfully, perform the following steps to complete the upgrade process.

### 5.1 Test the upgraded deployment

Run "enterprise-base-windows-aws-test"/"enterprise-base-linux-aws-test" workflow with the upgrade branch to test the upgraded deployment.

### 5.2 Delete the old deployment

Run "enterprise-base-windows-aws-destroy"/"enterprise-base-linux-aws-destroy" workflow with the main branch to delete the old deployment.

### 5.3 Copy the upgrade branch to the main branch

> The upgrade branch cannot be simply merged into the main branch, because the branches do not have common history. Instead, either the main branch must be reset to the upgrade branch, or content of the upgrade branch copied to the main branch. Copying the content preserves history of the main branch.

Checkout the main branch.

```bash
git checkout main
```

Create upgrade-merge branch from the main branch.

```bash
git checkout -b upgrade-merge
```

Remove all the files in the branch.

```bash
git rm -rf .
```

Copy the content of the upgrade branch to the upgrade-merge branch.

```bash
git checkout upgrade -- .
```

Commit and push the changes to the upgrade-merge branch.

```bash
git add --all
```

```bash
git commit -m "Upgrade to ArcGIS Enterprise <version>"
```

```bash
git push origin upgrade-merge
```

Create a pull request to merge the upgrade-merge branch to the main branch. Review the changes, merge the pull request, and delete the upgrade-merge branch.

## Conclusion

Upgrading an ArcGIS Enterprise deployment using the GitOps templates involves a series of well-defined steps to ensure a smooth and reliable transition to the new version. By adhering to these steps and performing the upgrade during a scheduled maintenance window, you can achieve a successful upgrade with minimal disruption to your ArcGIS Enterprise deployment.

Always ensure that you have a reliable backup and recovery plan in place before starting the upgrade process.

For further details and troubleshooting, refer to the [Upgrade ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm) documentation.
