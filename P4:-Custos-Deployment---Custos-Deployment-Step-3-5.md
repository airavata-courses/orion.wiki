## Deploy mysql

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

1. Run the following command to install pv for mysql database and using helm install, install bitnami/mysql

```
kubectl apply -f pv.yaml,pv1.yaml
helm install mysql bitnami/mysql -f values.yaml -n custos --version 8.8.8
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/1.png)

2. Verify the custos namespace. All pods should be running. This might take some minutes.

```
kubectl get all -n custos
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/2.png)