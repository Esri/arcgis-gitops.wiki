# GitOps Best Practices

This document outlines the best practices for deployment and operation of ArcGIS Enterprise site using GitOps methodologies.

## Use Feature Branches

Create a new branch for every new feature, bug fix, or experiment. Never work directly on the main (default) branch.

The main branch should always reflect a production-ready state.

## Protect the Main Branch

Configure repository settings to prevent direct pushes to the main branch. All changes should enter via Pull Requests (PRs) after a successful code review and CI/CD check.

## Use Pull Requests (PRs) and Code Reviews

PRs are an essential part of the modern workflow, facilitating peer review, automated testing (CI checks), and discussion before merging code into the main branch.

## Consider Using GitHub Environments

GitHub Environments (a GitHub Actions feature) provide isolated contexts for managing deployment targets, configurations, and security settings, such as development, staging, and production.

> For access to environments, environment secrets, and deployment branches in private or internal repositories, you must use GitHub Pro, GitHub Team, or GitHub Enterprise.

## Consider Using Blue-Green Upgrades

Though in-place upgrades are supported by the workflows, blue-green upgrades are the preferred method for production deployments. This method minimizes downtime and reduces risk by running two identical production environments.

## Consider Using GitHub Copilot

GitHub Copilot can assist in complex customization and configuration management tasks by providing AI-powered code suggestions.
