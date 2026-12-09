# AppFlow Demo Simple JS App

A simple JavaScript (Node.js/Express) application used to demonstrate deploying
an app with [AppFlow](https://github.com/vshn/appflow-demo).

The application lives in [`src`](./src) and the Kubernetes resources are
deployed with the Helm chart in [`helm`](./helm).

## Create an application and environment with AppFlow

Navigate to [AppFlow](https://control.vshn.net/appflow/apps) on the [VSHN Portal](https://control.vshn.net/) and click on `Create App with Environment`.

**AppFlow: Create App**
![AppFlow create App 1](docs/assets/appflow-create-app-part1.png)
* Name of your application: The name of your application.
This will be the first part of the namespace name that will be created.
* Name of environment: The name of the environment.
This will be the second part of the namespace name that will be created.
* Cluster: The cluster you want to deploy to.
* APPUiO Organization: The APPUiO Organization you want to use for
the deployment.

![AppFlow create App 2](docs/assets/appflow-create-app-part2.png)
Important settings here are:

* Branches to build: Deploy only the main branch. We'll keep it simple
and deploy only the main branch to the single prod environment.
* Deploy using helm-chart: We use a Helm chart to deploy the resources.
To allow for other files in the repository,
the Helm chart is located in the `helm` directory.
* Automatic deployment: A push to the main branch should trigger the deployment of changes.

You should then see the created application with its environment, in this case, `prod`.

**AppFlow: Download pipeline and CI variables**
![AppFlow setup CI](docs/assets/appflow-download-pipeline-secrets.png)
1. Download GitHub workflow
2. Show CI variables
