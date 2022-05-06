## Initial Steps

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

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

6. Create the namespaces, custos, keycloak and vault using the following commands

```
create namespace custos
create namespace keycloak
create namespace vault
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/17.png)

7. Create a hashicorp directory and give `777` permission on all the 3 VM's

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/18.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/19.png)