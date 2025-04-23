To get started with *ArcGIS Automation using GitHub Actions* follow step-by-step instructions to deploy ArcGIS Enterprise on on various operating systems and cloud platforms.

## Amazon Web Services

Get started by provisioning the core AWS resources for the ArcGIS Enterprise site.

* [Getting Started in AWS](Getting-Started-in-AWS)

### ArcGIS Enterprise

Once the core AWS resources for the ArcGIS Enterprise Site are provisioned, you can deploy the "base ArcGIS Enterprise" on Linux or Windows or "ArcGIS Enterprise on Kubernetes".

* [Deploy Base ArcGIS Enterprise on Linux in AWS](Deploy-Base-ArcGIS-Enterprise-on-Linux-in-AWS)
* [Deploy Base ArcGIS Enterprise on Windows in AWS](Deploy-Base-ArcGIS-Enterprise-on-Windows-in-AWS)
* [Deploy ArcGIS Enterprise on Kubernetes in AWS](Deploy-ArcGIS-Enterprise-on-Kubernetes-in-AWS)

#### Additional Server Roles

Once the base ArcGIS Enterprise is deployed, you can deploy additional server roles to the ArcGIS Enterprise site.

* ArcGIS GIS Server
* ArcGIS Image Server
* ArcGIS Knowledge Server
* ArcGIS Mission Server
* ArcGIS Notebook Server
* ArcGIS Video Server
* ArcGIS Workflow Manager Server

> These server roles are not supported in the current release of "ArcGIS Automation using GitHub Actions".

### Standalone ArcGIS Server

ArcGIS Server can also be deployed as a stand-alone system, without being federated with an ArcGIS Enterprise portal.

* [Deploy ArcGIS Server on Linux in AWS](Deploy-ArcGIS-Server-on-Linux-in-AWS)

## Microsoft Azure

The current release of "ArcGIS Automation using GitHub Actions" only supports ArcGIS Enterprise on Kubernetes deployments in Microsoft Azure.

* [ArcGIS Enterprise on Kubernetes in AKS](ArcGIS-Enterprise-on-Kubernetes-in-AKS)

## Destroying Deployments

Refer to the deployment-specific walkthroughs at the end of the "deploy" guides for detailed instructions on destroying deployments and cleaning up the associated resources.
