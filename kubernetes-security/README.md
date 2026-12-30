# Настройка сервисных аккаунтов и ограничение прав для них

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

# создание глобального гейтвея, который реконсилирует HTTPRoute'ы из любых неймспейсов
kubectl --namespace traefik apply --filename - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: cluster-gateway
spec:
  gatewayClassName: traefik
  listeners:
  - name: web
    protocol: HTTP
    # чтобы traefic контроллер смог настроить этот гейтвей,
    # порт должен быть таким же как значение аргумента --entryPoints.web.address у контейнера в traefik поде
    port: 8000
    allowedRoutes:
      namespaces:
        from: All
EOF
```

## Выполнение ДЗ

Сначала создается неймспейс:

```sh
kubectl apply --filename namespace.yaml
```

### Сервисный аккаунт `monitoring`

Создаем кластерную рль `metrics-viewer`, которая дает доступ к эндпоинту /metrics:

```sh
kubectl apply --filename - <<EOF
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: metrics-viewer
rules:
- nonResourceURLs:
  - /metrics
  verbs:
  - get
EOF
```

Создаем в неймспейсе домашки сервис акк `monitoring`:

```sh
kubectl apply --filename - <<EOF
kind: ServiceAccount
apiVersion: v1
metadata:
  name: monitoring
  namespace: homework
EOF
```

Назначаем этому акку кластерную роль `metrics-viewer`:

```sh
kubectl apply --filename - <<EOF
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: monitoring-contains-metrics-viewer
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: metrics-viewer
subjects:
- apiGroup: ""
  kind: ServiceAccount
  name: monitoring
  # это обязательно, т.к. сам сервис акк существует в неймспейсе
  namespace: homework
EOF
```

Убеждаемся, что сервис акк `monitoring` будет иметь доступ к /metrics, когда запустится в поде из неймспейса `homework`:

```sh
kubectl auth can-i get /metrics --as=system:serviceaccount:homework:monitoring
```

Теперь можно создать деплоймент, который будет использовать этот сервисный акк и сможет сходить за метриками:

```sh
kubectl apply \
  --filename pvc.yaml \
  --filename cm.yaml \
  --filename deployment.yaml \
  --filename service.yaml \
  --filename httpRoute.yaml
```

И проверить, что веб сервер работает как раньше + отдает метрики по новому пути:

```sh
# чтобы внешний адрес появился и отвечал на запросы, должен быть активен minikube tunnel
INGRESS_IP=$(kubectl --namespace traefik get svc traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# обычный запрос
curl --resolve homework.otus:80:$INGRESS_IP http://homework.otus/index.html

# запрос файла из примонтированной конфиг мапы
curl --resolve homework.otus:80:$INGRESS_IP http://homework.otus/conf/file

# запрос метрик для задания со *
curl --silent --resolve homework.otus:80:$INGRESS_IP http://homework.otus/metrics.html | head -n 20
```

### Сервисный аккаунт `cd` и его контекст

Создаем в неймспейсе домашки сервис акк `cd`:

```sh
kubectl apply --filename - <<EOF
kind: ServiceAccount
apiVersion: v1
metadata:
  name: cd
  namespace: homework
EOF
```

Чтобы выдать сервис акку кластерную роль `admin`, которая будет действовать только в неймспейсе домашки, а не во всем кластере, нужно использовать именно `RoleBinding` с указанием неймспейса домашки в metadata:

```sh
kubectl apply --filename - <<EOF
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: cd
  namespace: homework  # где будут действовать права
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: admin
subjects:
- apiGroup: ""
  kind: ServiceAccount
  name: cd
  namespace: homework  # где создан сервис акк
EOF
```

Проверка эффективных прав сервис акка:

```sh
# доступ внутри неймспейса домашки должен быть
kubectl --namespace homework auth can-i create deployments --as=system:serviceaccount:homework:cd

# доступов внутри другого неймспейса быть не должно
kubectl --namespace default auth can-i create deployments --as=system:serviceaccount:default:cd
```

Генерация JWT токена для сервис акка с временем действия 1 день:

```sh
kubectl --namespace homework create token cd --duration 24h > token
```

Создание kubeconfg для сервис акка:

```sh
# добавить cd акк в директиву users
kubectl config set-credentials cd \
  --token $(cat token)

# добавить новый контекст в директву contexts
kubectl config set-context cd-context \
  --cluster=minikube \
  --namespace=homework \
  --user=cd
```

Проверка, что с помощью сгенерированного kubeconfig контектса можно общаться с Kube API:

```sh
# проверка наличия права в неймспейсе домашки
kubectl --context cd-context --namespace homework get pod
> NAME                        READY   STATUS    RESTARTS   AGE
> site-app-6c595f9bfc-5qh8x   1/1     Running   0          4h55m
> site-app-6c595f9bfc-nzfkm   1/1     Running   0          4h56m
> site-app-6c595f9bfc-pbm9m   1/1     Running   0          4h56m

# проверка отсутсвтия права в другом неймспейсе
kubectl --context cd-context --namespace kube-system get pod
> Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:homework:cd" cannot list resource "pods" in API group "" in the namespace "kube-system"
```
