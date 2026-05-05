> This document is a draft.

This document describes the upgrade procedure for base ArcGIS Enterprise on AWS deployed using the ArcGIS GitOps templates.

## Upgrade Considerations

Upgrading ArcGIS Enterprise is a complex process that may involve updating or modifying core infrastructure resources, such as networking, configuration management software, deployment infrastructure, operating systems, and third-party software, in addition to the ArcGIS Enterprise software itself. Even if these upgrades are not strictly necessary, it is advisable to keep all software and infrastructure up to date.

The [upgrade process for ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm) is described in the ArcGIS Enterprise documentation.

This guide covers scenarios where the ArcGIS Enterprise was created using an earlier version of the GitOps templates. Each release of the templates supports a range of ArcGIS Enterprise versions, which are listed in the README file of the templates. An upgrade is supported by a template if both the current and target versions are supported by the template release.

> If the enterprise was not created using the templates, migration to the GitOps templates is also possible if certain settings of the original enterprise match those used by the templates (see [settings that must match between environments](https://enterprise.arcgis.com/en/portal/latest/administer/linux/overview-backup-restore-web-gis.htm#ESRI_SECTION1_725C61114E944C719484098ED0C80DC0)), that allows using WebGISDR tool to transfer data between the enterprises.

> New enterprises created using the latest version of the templates with default settings also may introduce changes in infrastructure and application configuration that do not match those of the original enterprise. However, the new templates are expected to provide an option to keep backward compatibility with the original enterprise settings for the ArcGIS Enterprise versions supported by the templates.

A reliable upgrade process requires a working Business Continuity/Disaster Recovery (BC/DR) plan. See Backups and Disaster Recovery procedures for enterprise's deployments recommended for the templates.

## 1. Create Upgrade Branch

The standby upgrade enterprise is a replica of the primary enterprise that will be upgraded to the target ArcGIS Enterprise version. The upgrade enterprise should be created using the latest stable version of the templates from [arcgis-gitops](https://github.com/Esri/arcgis-gitops) repository used to create the enterprise.

This guide assumes that the primary enterprise matches the latest commit on the main branch of the private enterprise's repository.

### 1.1 Clone the enterprise's repository

Login to GitHub and clone the private enterprise's repository. Replace "MyOrg" and "MyEnterprise" with the actual GitHub organization and repository names.

```bash
git clone git@github.com:MyOrg/MyEnterprise.git
```

```bash
cd MyEnterprise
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

Replace `<release branch>` with the arcgis-gitops repository's release branch name (for example `v0.2.0`) and checkout the release branch.

```bash
git checkout <release branch>
```

Push the release branch to the enterprise's repository.

```bash
git push origin <release branch>
```

Create an upgrade branch from the release branch and push it to the enterprise's repository.

```bash
git checkout -b upgrade
```

```bash
git push origin upgrade
```

### 1.3 Merge configuration from the main branch into the upgrade branch

Enable the workflows and update the enterprise configuration to match the primary enterprise.

Create "config-update" branch to merge the configuration from the primary enterprise into the upgrade branch leveraging the GitHub merge tool.

```bash
git checkout -b config-update
```

Enable the workflows by copying the enterprise's workflow files to `.github/workflows/`.

```bash
cp -r aws/arcgis-enterprise-core/workflows/* .github/workflows/
```

For example, for Windows:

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

Change "enterprise_id" in all the JSON config files of the config directory (config/aws/) to a new enterprise id, for example `gis121`.

> The "enterprise_id" value must contain up to 6 lowercase letters, numbers, and hyphens. It must start with a letter and end with a letter or number.

Change "is_upgrade" property in application.tfvars.json configuration files of the enterprise's deployments to `false`.

> If the templates were modified/customized, the relevant changes also must be merged into the config-update branch.

> Consider upgrading the operating system along with the application upgrades by changing the "os" property in image.vars.json and application.tfvars.json configuration files.

Commit and push the changes to the config-update branch.

```bash
git add --all
```

```bash
git commit -m "Update enterprise configuration"
```

```bash
git push origin config-update
```

Create a pull request to merge the config-update branch to the upgrade branch. Review the changes, merge the pull request, and delete the config-update branch.

## 2. Create the Core AWS Resources for the Standby Enterprise

New versions of the templates may require changes in the IAM policies, the core AWS resources, and the Chef automation resources.

### 2.1 Update the IAM policies

Compare the IAM policies specified for the new release of the templates with policies in the AWS account. Update the policies if required.

> To prevent the upgrade process from accidental changes to the primary enterprise, consider using environment secrets and separate IAM users with different policies for primary and standby enterprises. The IAM policies should the use conditions for ArcGISEnterpriseID tag values to restrict access to the resources of the enterprises.

### 2.2 Create the core AWS resources

Run "enterprise-core-aws" workflow with the upgrade branch to create the core AWS resources such as VPC, subnets, and IAM roles for the standby enterprise.

> To make sure that the workflow runs do not destroy any critical resources, first run the workflows with terraform_command set to "plan" and check the logs for the changes that will be performed when the workflow runs with terraform_command set to "apply".

### 2.3 Update the Chef automation resources

Run "enterprise-automation-chef-aws" workflow with the upgrade branch to create Chef automation resources such as Chef Cookbooks for ArcGIS and CINC client.

## 3. Create Standby Upgrade Deployment

Replicate the primary deployment to a standby upgrade deployment created using the new version of the template.

### 3.1 Build AMI

Run "image" workflows with the upgrade branch for each deployment of the standby upgrade enterprise to build EC2 AMIs for the deployments.

### 3.2 Provision AWS Resources

Run "infrastructure" workflows with the upgrade branch for each deployment of the standby upgrade enterprise to provision AWS resources for the deployments.

### 3.3 Configure Applications

Run "application" workflows with the upgrade branch for each deployment of the standby upgrade enterprise to configure the deployment's applications.

### 3.4 Backup the primary deployment

Run "backup" workflows with the main branch for each deployment of the standby upgrade enterprise to back up the deployments.

> For base enterprise deployments set "backup_restore_mode" workflow input to "full" to create a full backup of the base enterprise deployment.

### 3.5 Restore the backup to the upgrade deployment

Run "restore" workflows with the upgrade branch to restore the backup to the upgrade deployment.

> For base enterprise deployments set "backup_restore_mode" workflow input to "full" to restore the backup to the upgrade deployment.

## 4. Upgrade the Standby Enterprise

Upgrade the standby enterprise to the target ArcGIS Enterprise version. The upgrade process involves deactivating the primary enterprise, creating an incremental backup of the primary enterprise's base deployment, restoring the standby upgrade enterprise's deployments from the backups, and running an in-place upgrades in the upgrade enterprise's deployments.

These steps involve the system downtime and should be performed during a scheduled maintenance window.

![Upgrade sequence](images/upgrades/upgrade-sequence.png "Upgrade sequence")

### 4.1 Deactivate the primary enterprise

Deactivate the primary enterprise or change it to read-only mode to prevent any changes to the data during the upgrade process.

> During the downtime, consider routing the enterprise's domains to a static "Under maintenance" enterprise.

### 4.2 Incremental backup and restore

Run "enterprise-base-windows-aws-backup"/"enterprise-base-linux-aws-backup" workflow with the primary branch and "backup_restore_mode" workflow input set to "incremental" to create an incremental backup of the primary base deployment.

### 4.3 Restore the incremental backup to the upgrade deployment

Run "enterprise-base-windows-aws-restore"/"enterprise-base-linux-aws-restore" workflow with the upgrade branch and "backup_restore_mode" workflow input set to "incremental" to restore the incremental backup to the upgrade base deployment.

### 4.4 Run in-place upgrade in the standby enterprise's deployments

Add authorization files for the new ArcGIS Enterprise version to `config/authorization/<ArcGIS version>` directory of the upgrade branch and update the authorization files paths in application.tfvars.json files of the enterprise's deployments.

Change "arcgis_version" property in application.tfvars.json file to the new ArcGIS Enterprise version and "is_upgrade" property to `true`.

Optionally, set "*_patches" properties in application.tfvars.json file to the lists of patch file names that must be installed with the upgrade.

Update "arcgis_version" and the "*_patches" properties in image.vars.json to match the values in application.tfvars.json file. Though the image.vars.json file is not used in the upgrade process, it is recommended to keep the values in sync for consistency.

Commit the changes to the upgrade branch and push the branch to GitHub.

Run "application" workflows with the upgrade branch for each deployment of the standby upgrade enterprise to in-place upgrade the applications in the deployments to the new ArcGIS Enterprise version.

### 4.5 Activate the standby upgrade enterprise

Activate the standby upgrade enterprise to make it the primary enterprise.

## 5. Complete the Upgrade

After the upgrade is completed successfully, perform the following steps to complete the upgrade process.

### 5.1 Test the upgraded deployment

Run "test" workflows with the upgrade branch for each deployment of the standby upgrade enterprise to test the upgraded deployment.

### 5.2 Delete the old enterprise

Run "destroy" workflows with the main branch for each deployment of the standby upgrade enterprise and for the core infrastructure to delete the old enterprise.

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

Upgrading an ArcGIS Enterprise using the GitOps templates involves a series of well-defined steps to ensure a smooth and reliable transition to the new version. By adhering to these steps and performing the upgrade during a scheduled maintenance window, you can achieve a successful upgrade with minimal disruption to your ArcGIS Enterprise.

Always ensure that you have a reliable backup and recovery plan in place before starting the upgrade process.

For further details and troubleshooting, refer to the [Upgrade ArcGIS Enterprise](https://enterprise.arcgis.com/en/get-started/latest/windows/upgrade-arcgis-enterprise.htm) documentation.
