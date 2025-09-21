# Установка и настройка Jaeger в Minikube

**Запускал на локальном окружении**  
- Minikube v1.30.1  
- Драйвер: Docker 20.10.24  
- MacBook Pro M4  

---

## 0. Очистка и запуск Minikube
```bash
minikube delete --all --purge
minikube start --driver=docker --cpus=4 --memory=6g
```

---

## 1. Подключение Helm-репозиториев
```bash
helm repo add jetstack https://charts.jetstack.io
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo update
```

---

## 2. Установка cert-manager
CRD нужно ставить отдельно.

```bash
export CM_VER=v1.14.5

# Устанавливаем CRD
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/${CM_VER}/cert-manager.crds.yaml

# Устанавливаем сам cert-manager
helm upgrade --install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --version ${CM_VER}
```

---

## 3. Установка Jaeger Operator
Ставим оператор так, чтобы он наблюдал за **всеми namespace**, включая `default`.

```bash
kubectl create namespace observability || true

helm upgrade --install jaeger-operator jaegertracing/jaeger-operator \
  -n observability \
  --set rbac.clusterRole=true \
  --set watchNamespace=""
```

---

## 4. Создание инстанса Jaeger
```bash
kubectl apply -f ./k8s/jaeger-instance-default.yaml
```

---

## 5. Проверка развёртывания
```bash
kubectl get jaeger -n default
kubectl get pods -n default -w
kubectl get svc -n default
```

---

## 6. Доступ к UI
```bash
kubectl port-forward -n default svc/simplest-query 16686:16686
```

Открываем в браузере: [http://localhost:16686](http://localhost:16686)

---

## 7. Сборка Docker-образов сервисов
Подключаем локальный Docker к Minikube:

```bash
eval $(minikube docker-env)
```

Собираем сервисы:

```bash
cd ./services/service-a 
docker build -t service-a:latest .

cd ./services/service-b 
docker build -t service-b:latest .
```

---

## 8. Деплой сервисов
```bash
kubectl apply -f ./k8s/services.yaml
kubectl -n task3 get pods,svc
```

---

## 9. Настройка переменных окружения
Задаём переменные, чтобы сервисы отправляли трейсы в Jaeger:

```bash
kubectl -n task3 set env deploy/service-a \
  OTEL_EXPORTER_OTLP_ENDPOINT=http://simplest-collector.default.svc.cluster.local:4318 \
  OTEL_TRACES_SAMPLER=always_on

kubectl -n task3 set env deploy/service-b \
  OTEL_EXPORTER_OTLP_ENDPOINT=http://simplest-collector.default.svc.cluster.local:4318 \
  OTEL_TRACES_SAMPLER=always_on

kubectl -n task3 rollout restart deploy/service-a deploy/service-b
kubectl -n task3 rollout status deploy/service-a
kubectl -n task3 rollout status deploy/service-b
```

---

## 10. Тестовый вызов
```bash
kubectl -n task3 run tmp --rm -it --image=curlimages/curl:8.7.1 --restart=Never -- \
  curl -s http://service-a:8080/
```

**Пример вывода:**
```log
{"service":"a","message":"Hello from A","b_response":{"service":"b","message":"Processed request","ts":"2025-09-21T17:43:08.007143Z"}}
pod "tmp-debug" deleted
```

---

## 11. Проверка в Jaeger UI
Открываем [Jaeger UI](http://localhost:16686), ищем трейсы по сервисам.  
Пример скриншота: `./Jaeger UI/jaeger-trace.png`

---
