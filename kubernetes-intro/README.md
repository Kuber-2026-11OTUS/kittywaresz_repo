# Знакомство с решениями для запуска локального Kubernetes кластера, создание первого pod

Бутстрап локального minikube кластера:

```sh
minikube start --driver=docker
```

Создание ресурсов для ДЗ:

```sh
kubectl config use-context minikube

kubectl apply --filename namespace.yaml

kubectl apply --filename pod.yaml
```

Проверка:

```sh
kubectl --namespace homework port-forward pods/site --address 127.0.0.1 8000:8000 &

wget http://127.0.0.1:8000
```
