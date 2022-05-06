## Custos Deployment Step 2 - Configuring clusters on Rancher

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment)

### Create and Setup VM's

1. Create 3 VM's on Jetstream 1
2. Setup local SSH on all 3 VM's to access it using SSH
   Follows the below steps:
      a. Generate a ssh-keygen on your local machine
      b. Add the public key to the `authorized_keys` file in the `.ssh` folder in the VM's
3. Setup password for the VM's using the command `sudo passwd <username_for_vm>`

### Setting up the Master Node

1. Click on Add cluster on the top right corner and select Existing Nodes

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/1.png)

2. Enter any name for the cluster

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/2-1.png)

3. Select the network provider as Calico

> Selecting the default provider was causing issues. Fixed this by referring to [Team Terra] (https://github.com/airavata-courses/terra/wiki/Step-2:-Setting-up-Kubernetes-cluster-using-Rancher)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/2-2.png)

4. Select etcd, Contol Plane and worker for the Master node.<br/> 

   Click on advanced options.<br/>

   Add the ip address of your master node and the node name.<br/>

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/3.png)

5. A command is generated below based on the above settings.<br/>
  
   This command is to be run on the Master node. The outputs are also given below.<br/>

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/4.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/5.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/6.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/7.png)

6. Wait for a while until the provisioning is completed and the master node is started and active. Once it is active, click on the 3 dots on the right hand side of the cluster and click on edit.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/8.png)

7. Scroll till the bottom of the page and add the ip and the node name for the 2nd VM as worker node.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/9.png)

8. Copy the generated command and run on the node for the worker to be created. The outputs are also given below.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/10.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/11.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/13.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/14.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/15.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/16.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/17.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/18.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/Rancher%20Setup/19.png)