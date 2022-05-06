## Deploy Vault

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

1. Run the following command to install hashicorp vault

```
helm install vault hashicorp/vault --namespace vault -f values.yaml --version 0.10.0
```  

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/2.png)

2. Modify the host name in the ingress.yaml file as below

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/3.png)

3. Run the yaml file using the below commands

```
kubectl apply -f ingress.yaml -n vault
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/5.png)

4. Wait for sometime and run the below command to check if the certificate is true

```
kubectl get certificate -n vault
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/6.png)

5. Once the certificate is true, check if all the pods are up using the following command

```
kubectl get all -n vault
```
The output should look like the following screenshot

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/4.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/7.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/8.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/9.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/10.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/11.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/vault/13.png)
