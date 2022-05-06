## Custos Deployment Step 2 - Custos Setup

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment)

> We started our Custos Setup on Jetstream 2 instances. The Jetstream 2 instances don't work well with this setup. We gave a couple of attempts to the Jetstream 2 approach but faced the following issues:-
> - Keycloak pods go into CrashBackLoopOff state (1st attempt)
> - Vault pods go into CrashBackLoopOff state (2nd attempt)<br/>
> To fix these issues and many other issues other teams were facing in Jetstream 2, we started the deployment on Jetstream 1

### Initial Steps

The yaml files are all in the branch https://github.com/airavata-courses/orion/tree/custos-deployment <br/>

On the master branch, run the following commands:- 

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/3.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/4.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/5.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/6.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/7.png)

### Deploy Cert-Manager
