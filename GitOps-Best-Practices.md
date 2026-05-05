This document outlines the best practices for deployment and operation of ArcGIS Enterprise using GitOps methodologies.

## Consider Following the GitHub Flow Workflow

[GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) is a lightweight, branch-based workflow that complements GitOps by using PR-driven changes to provide a simple, auditable, and automation-friendly way to continuously reconcile production systems to the desired state declared in Git.

## Consider Protecting the Main Branch

The main branch should always reflect a production-ready state.

Configure repository settings to [prevent direct pushes to the main branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule), ensuring all changes enter via Pull Requests (PRs) after a successful code review and CI/CD check.

## Consider Using Workflow Triggers on Pull Requests

The repository does not provide a single CI/CD pipeline that automatically deploys changes when code is merged into the main branch. Instead, it provides modular GitHub Actions workflows that can be triggered as needed to create or upgrade ArcGIS Enterprise deployments.

The workflows are configured to run manually using workflow_dispatch trigger. However, you can customize the workflows to be triggered automatically based on your requirements. Some common customizations include:

* `*-backup` workflows can be modified to be triggered periodically using the `schedule` trigger.
* To check the terraform execution plans on configuration changes, the `enterprise-*` and `*-infrastructure` workflows can be modified to be triggered on pull requests with `terraform_command` set to `plan` instead of `apply`.
* `verify-enterprise-config-*` workflows can be modified to be triggered on any pull request to verify integrity of the configuration changes.

## Consider Using GitHub Environments

[GitHub Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) (a GitHub Actions feature) provide isolated contexts for managing deployment targets, configurations, and security settings, such as development, staging, and production.

> For access to environments, environment secrets, and deployment branches in private or internal repositories, you must use GitHub Pro, GitHub Team, or GitHub Enterprise.

## Consider Using Blue-Green Upgrades

Though in-place upgrades are supported by the workflows, blue-green upgrades are the preferred method for production deployments. This method minimizes downtime and reduces risk by running two identical production environments.

## Consider Using GitHub Copilot

[GitHub Copilot](https://github.com/features/copilot) can assist in complex customization and configuration management tasks by providing AI-powered code suggestions.
