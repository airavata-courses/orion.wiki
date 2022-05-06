## Deploy mysql

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

1. Run the following command to install pv for mysql database

```
kubectl apply -f pv.yaml,pv1.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/1.png)

2. Using helm install, install bitnami/mysql

```
helm install mysql bitnami/mysql -f values.yaml -n custos --version 8.8.8
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/mysql/2.png)