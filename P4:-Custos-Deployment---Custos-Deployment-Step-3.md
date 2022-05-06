## Custos Deployment Step 3 - Custos Setup

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment)

> We started our Custos Setup on Jetstream 2 instances. The Jetstream 2 instances don't work well with this setup. We gave a couple of attempts to the Jetstream 2 approach but faced the following issues:-
> - Keycloak pods go into CrashBackLoopOff state (1st attempt)
> - Vault pods go into CrashBackLoopOff state (2nd attempt)<br/>
> To fix these issues and many other issues other teams were facing in Jetstream 2, we started the deployment on Jetstream 1

### Initial Steps

The yaml files are all in the branch https://github.com/airavata-courses/orion/tree/custos-deployment <br/>

On the master node, follow the steps:-

1. Open the cluster link on the Rancher UI. Click on the kubeconfig file on the top right corner:-

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/1.png)

2. Copy the file content and paste it into the `~/.kube/config` file. If this file or folder does not exist, create one like we have done below:-

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/3.png)

Modify the file and save.

3. The kubectl command won't already be installed. The following command can be used to install it or you could refer [kubectl page](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) for installing using `curl` command.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/5.png)

4. You can clone our repository and switch to the `custos-deployment` branch to get access to the yaml files. You can also copy these files into your repository and use that instead. We have used [Team Scapsulators's](https://github.com/airavata-courses/scapsulators/tree/custos-deployment-development) branch to create our branch.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/6.png)

5. Install helm using `sudo snap`

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Initial%20Steps/7.png)

### Deploy Cert-Manager

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/cert-manager/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/cert-manager/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/cert-manager/3.png)

### Deploy Keycloak

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/3.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/4.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/5.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/6.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/7.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/8.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/9.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/10.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/11.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/13.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/14.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/15.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/16.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/17.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/18.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/19.png)

### Deploy Consul

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/3.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/4.png)

### Deploy Vault

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/2.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/3.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/4.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/5.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/6.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/7.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/8.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/9.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/10.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/11.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/13.png)

### Deploy mysql

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/1.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/2.png)