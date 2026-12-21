# КТ2 Kubernetes

## Задание

Развернуть в kind-кластере многокомпонентное приложение:

- Frontend (можно взять nginx-конфигурацию из модуля Terraform как отправную точку) - Deployment + Service
- Backend - свой собранный образ (Python/Node/что угодно), Deployment + Service
- ConfigMap - конфигурация backend (например, адрес, к которому он стучится, или текстовое сообщение)
- Secret - хотя бы одно "чувствительное" значение (даже условное, для тренировки механики kubectl create secret)
- Ingress - единая точка входа снаружи, с маршрутизацией / -> frontend, /api -> backend

Что сдается:
1. Все YAML-манифесты (в репозитории)
2. Скриншот/вывод kubectl get all в работающем состоянии
3. Скриншот/вывод успешного запроса через Ingress к обоим сервисам
4. Скриншоты оформить в ридми вместе с заданием

## Что сделал

frontend - nginx отдает одну html страницу (папка frontend)

backend - простой сервер на node.js, отвечает на /api и возвращает json с сообщением из configmap и флагом что API_KEY из секрета есть (папка backend)

Манифесты лежат в папке k8s:
- frontend-deployment.yaml, frontend-service.yaml
- backend-deployment.yaml, backend-service.yaml
- configmap.yaml - там MESSAGE
- secret.yaml - там API_KEY (значение условное)
- ingress.yaml - / идет на frontend, /api на backend

По 2 реплики у фронта и бэка. ConfigMap и Secret подключаются в backend через envFrom.

В kind-config.yaml проброшен 80 порт на 8080, поэтому заходить надо на localhost:8080.

## Как запустить

Создать кластер:

```
kind create cluster --name practice --config kind-config.yaml
```

Собрать образы и закинуть в kind:

```
docker build -t my-frontend:1.0 ./frontend
docker build -t my-backend:1.0 ./backend
kind load docker-image my-frontend:1.0 --name practice
kind load docker-image my-backend:1.0 --name practice
```

Поставить ingress-nginx:

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
```

Задеплоить все:

```
kubectl apply -f k8s/
```

Секрет можно было создать и командой вместо secret.yaml:

```
kubectl create secret generic backend-secret --from-literal=API_KEY=training-only-secret
```

## Скриншот

![screenshot](screenshtos/1.png)

## Удалить

```
kubectl delete -f k8s/
kind delete cluster --name practice
```
