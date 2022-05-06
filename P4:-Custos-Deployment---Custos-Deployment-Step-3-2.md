## Deploy Keycloak

[Back to Home](https://github.com/airavata-courses/orion/wiki/P4:-Custos-Deployment---Custos-Deployment-Steps)

1. Change directory to the postgres folder as shown in the screenshots below and create a repo using the help command for the postgres database

```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/1.png)

2. Create pv's for each of the postgres mounts using the following command

```
kubectl apply -f pv.yaml,pv1.yaml,pv2.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/2.png)

3. Run the following commands

```
helm install keycloak-db-postgresql bitnami/postgresql -f values.yaml -n keycloak --version 10.12.3
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/4.png)

```
cd ..
kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/crds.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/5.png)

```
kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/olm.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/6.png)

```
git clone https://github.com/keycloak/keycloak-operator
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/7.png)

```
cp operator.yaml keycloak-operator/deploy/
cd keycloak-operator
make cluster/prepare
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/8.png)

```
kubectl apply -f deploy/operator.yaml -n keycloak
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/9.png)

```
cd ..
kubectl apply -f keycloak-db-secret.yaml -n keycloak
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/10.png)

```
kubectl apply -f custos-keycloak.yaml -n keycloak
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/11.png)

4. Modify the ingress file as below with modifications in the domain name

```
nano ingress.yaml
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/12.png)

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/13.png)

5. Run the following commands

```
kubectl apply -f ingress.yaml -n keycloak
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/15.png)

```
kubectl get secret credential-custos-keycloak -o yaml -n keycloak
```

![img](https://github.com/airavata-courses/orion/blob/a4-documents/documents/custos-deployment/InstallationSteps/keycloak/16.png)

6. Run the following command to get the password and save it

```
echo "passwordhere" | base64 --decode
```
