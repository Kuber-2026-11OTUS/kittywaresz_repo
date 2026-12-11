# Kubernetes controllers. ReplicaSet, Deployment, DaemonSet

Бутстрап локального minikube кластера:

```sh
cluster_name=otus

minikube --profile $cluster_name start --nodes 2 --driver=docker

kubectl label node $cluster_name-m02 node-role.kubernetes.io/worker=worker homework=true
```

Создание ресурсов для ДЗ:

```sh
cluster_name=otus

kubectl config use-context $cluster_name

kubectl apply --filename namespace.yaml

kubectl apply --filename deployment.yaml
```

Проверка:

```sh
cluster_name=otus

kubectl config use-context $cluster_name

watch -n 5 kubectl --namespace homework get pod -o wide

kubectl --namespace homework set image deployments/site-app content-server=nginx:1.31.10

# сделать rollout деплоймента
kubectl --namespace homework rollout undo deployment/site-app
```
