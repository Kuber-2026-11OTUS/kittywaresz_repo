# Volumes, StorageClass, PV, PVC

## Настройка кластера

Бутстрап локального minikube кластера:

```sh
minikube --profile otus start --driver=docker

# чтобы LoadBalancer сервис traefik'а получил ExternalIP,
# https://minikube.sigs.k8s.io/docs/handbook/accessing/#loadbalancer-access
# нужно запустить в отдельном терминале
minikube --profile otus tunnel
```

Установка Gateway API CRD'шек и Traefic в качестве контроллера + `GatewayClass`:

```sh
# kubectl config use-context $cluster_name

kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml

# https://doc.traefik.io/traefik/getting-started/kubernetes/#install-traefik
cat << EOF | helm --namespace traefik install traefik oci://ghcr.io/traefik/helm/traefik \
  --create-namespace \
  --wait \
  --values -
providers:
  kubernetesGateway:
    enabled: true
EOF
```

## Выполнение ДЗ

Создание кастомного StorageClass:

```yaml
# kubectl config use-context $cluster_name

kubectl apply --filename storageClass.yaml
```

Создание пользовательских ресурсов:

```sh
# kubectl config use-context $cluster_name

kubectl apply \
  --filename namespace.yaml \
  --filename pvc.yaml \
  --filename cm.yaml \
  --filename deployment.yaml \
  --filename service.yaml \
  --filename gateway.yaml \
  --filename httpRoute.yaml
```

## Проверка ДЗ

Проверка, что трафик доходит до подов через гейтвей:

```sh
# kubectl config use-context $cluster_name

# чтобы внешний адрес появился и отвечал на запросы, должен быть активен minikube tunnel
INGRESS_IP=$(kubectl --namespace traefik get svc traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# обычный запрос
curl --resolve homework.otus:80:$INGRESS_IP http://homework.otus/index.html

# запрос файла из примонтированной конфиг мапы
curl --resolve homework.otus:80:$INGRESS_IP http://homework.otus/conf/file
```
