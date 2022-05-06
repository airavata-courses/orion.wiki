## Custos Deployment Step 4 

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment)

### Deploy Custos

1. On the master node, assign labels to all the 3 VM's using the following command

```
kubectl label nodes node_name custosServiceWorker="enabled"
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/1.png)

2. Delete all the pods in the `ingress-nginx` namespace

```
kubectl delete all -n ingress-nginx
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/2.png)

3. Redeploy ingress-nginx services using the following command

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/baremetal/deploy.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/3.png)

4. Verify if the services are deployed using the following command

```
kubectl get svc -n ingress-nginx
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/4.png)

From the above output, get the https port number of the ingress-nginx controller. In our case it is `31701`

5. Check if the vault url works using this port number.

https://js-157-10.jetstream-cloud.org:31701/ui/vault/auth

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/5.png)

6. Also verify keycloak using the following url

https://js-157-10.jetstream-cloud.org:31701/auth

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/6.png)

At this step, we created a new VM for the maven installation. This can be done from your local machine as well. Refer [this](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Step-4---mavenVM) for creating new VM for the maven installation.

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/7.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/8.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/9.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/10.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/11.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/13.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/14.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/15.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/16.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/17.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/18.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/custos/19.png)