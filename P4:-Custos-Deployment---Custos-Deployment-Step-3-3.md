## Deploy Consul

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

Run the following commands

```
helm repo add hashicorp https://helm.releases.hashicorp.com
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/1.png)

```
kubectl apply -f pv.yaml,pv1.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/2.png)

```
kubectl apply -f storage.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/3.png)

```
helm install consul hashicorp/consul --version 0.31.1 -n vault --values config.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/consul/4.png)
