# Podinfo и Redis в Docker Compose и Kubernetes

Podinfo 6.9.4 принимает HTTP-запросы на порту 9898. В Compose приложение обращается к Redis по адресу `redis:6379`. В Kubernetes две реплики Podinfo используют общий Redis через `redis-service:6379`. Адрес, цвет и приветствие задаёт ConfigMap `podinfo-config`.

Команды рассчитаны на PowerShell из корня репозитория. Нужны запущенный Docker Desktop в режиме Linux-контейнеров, Docker Compose v2 и curl.exe. Для Kubernetes дополнительно нужны Minikube и kubectl. Режимы запуска независимы.

## Собственный образ

Dockerfile задаёт цвет и приветствие по умолчанию. При запуске можно изменить только сообщение. Compose и Kubernetes используют исходный образ из задания.

```powershell
docker build -t my-podinfo:1.0 .
docker run -d --name podinfo-demo -p 127.0.0.1:8081:9898 -e "PODINFO_UI_MESSAGE=Hello Docker" my-podinfo:1.0
curl.exe http://localhost:8081/
docker stop podinfo-demo
docker rm podinfo-demo
```

## Docker Compose

Освободите порт 8080. При конфликте проверьте владельца через `Get-NetTCPConnection -LocalPort 8080 -State Listen`. В учебном окружении порт занимал Jenkins. Проброс `8080:9898` направляет запросы на HTTP-порт Podinfo. При `8080:8080` браузер получал пустой ответ.

```powershell
docker compose config --quiet
docker compose up -d --wait
docker compose ps
curl.exe -fsS --retry 10 --retry-all-errors --retry-delay 1 http://localhost:8080/readyz
```

Откройте [Podinfo](http://localhost:8080). Compose ждёт успешного `redis-cli ping`, но сам HTTP-сервер Podinfo может ещё запускаться. Перед записью дождитесь успешного ответа на `/readyz`.

### Сохранность данных

```powershell
$url = "http://localhost:8080/cache/message"
curl.exe -X POST --data-binary "Hello Docker" $url
curl.exe -i $url
docker compose up -d --no-deps --force-recreate podinfo
# После каждого запуска дождитесь /readyz и повторите GET.
curl.exe -i $url
docker compose down
docker compose up -d --wait
curl.exe -i $url
```

Проверка на отдельном стенде с временным томом и свободным портом дала следующие результаты.

| После какого действия выполнен GET | Результат | Причина |
|---|---|---|
| Запись ключа `message` | HTTP 200, `Hello Docker` | Redis принял значение |
| Пересоздание Podinfo | HTTP 200, `Hello Docker` | Контейнер Redis продолжал работать |
| `down` и повторный запуск | HTTP 200, `Hello Docker` | Redis восстановил данные из сохранённого тома `redis-data`, подключённого к `/data` |
| `down -v` и повторный запуск | HTTP 404 | Старый том удалён, новый Redis не нашёл ключ |

**Осторожно.** Команда `docker compose down -v` удаляет том проекта вместе с данными. Для обычной остановки используйте `docker compose down`. Счётчик Ping хранится в браузере и не показывает состояние Redis.

### Остановка Redis

```powershell
docker compose stop redis
curl.exe -i http://localhost:8080/
curl.exe -i --max-time 8 http://localhost:8080/cache/message
docker compose logs --tail 30 podinfo redis
docker compose up -d --wait
curl.exe -i http://localhost:8080/cache/message
docker compose down
```

Во время проверки без Redis главная страница вернула HTTP 200, а запрос к кешу превысил тайм-аут 8 секунд. После восстановления Redis API снова ответил. В этом прогоне ключ отсутствовал (HTTP 404). Сохранность записанного значения проверена отдельно в таблице выше.

## Minikube

Перед применением убедитесь, что выбран локальный контекст `minikube`. Namespace создаётся первым.

```powershell
minikube start --driver=docker
kubectl config current-context
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl rollout status deployment/redis -n dev
kubectl rollout status deployment/podinfo -n dev
kubectl get pods,svc -n dev
minikube service podinfo-service -n dev
```

На Windows оставьте терминал с туннелем открытым. Для Postman можно запустить `kubectl port-forward -n dev service/podinfo-service 8080:80` и открыть http://localhost:8080. Такой проброс выбирает один Pod. Распределение запросов проверяйте изнутри кластера.

### Масштабирование и общее состояние

```powershell
kubectl scale deployment/podinfo -n dev --replicas=5
kubectl rollout status deployment/podinfo -n dev
kubectl get pods -n dev -l app=podinfo -o wide
kubectl run traffic-check -n dev --rm -i --restart=Never --image=curlimages/curl -- sh -c 'for i in $(seq 1 50); do curl -sS http://podinfo-service/ | grep hostname; done | sort | uniq -c'
kubectl scale deployment/podinfo -n dev --replicas=2
kubectl rollout status deployment/podinfo -n dev
```

Каждый запуск curl открывает новое соединение. Сопоставьте `hostname` с именами Pod. В конце опыта готовы две реплики. Точные счётчики запросов для пяти реплик не сохранились.

Для проверки общего состояния выберите два разных имени из `kubectl get pods -n dev -l app=podinfo`. В отдельных терминалах запустите `kubectl port-forward -n dev pod/<имя> 8081:9898` для первого и аналогичный проброс на 8082 для второго.

```powershell
curl.exe --data-binary "Hello Docker" http://localhost:8081/cache/message
curl.exe -i http://localhost:8082/cache/message
$firstPod = Read-Host "Имя первого Pod"
kubectl delete pod -n dev $firstPod
kubectl get pods -n dev -l app=podinfo -w
```

Дождитесь `1/1` у замены, остановите наблюдение через Ctrl+C и повторите проброс 8081 для нового Pod. Ожидается, что `curl.exe http://localhost:8081/cache/message` вернёт `Hello Docker`, поскольку Redis остался прежним. Ответы этого опыта не сохранены. Для самого Redis в Kubernetes постоянный том не настроен.

## Результаты экспериментов в Kubernetes

| Сценарий | Состояние Pod | Перезапуск контейнера | Доступность приложения через Service | Причина |
|---|---|---|---|---|
| Удаление Pod | `7j4xz` удалён, новый Pod `7fdm2` стал `Running 1/1` | Нет, у нового Pod `RESTARTS=0` | Вторая реплика оставалась готовой | Контроллер ReplicaSet создал новый Pod и восстановил число реплик до двух. |
| Падение приложения (`GET /panic`) | Тот же Pod после восстановления вернулся в `Running 1/1` | Да, за эксперимент счётчик вырос с 0 до 2 | На время восстановления оставалась вторая реплика | Процесс завершился с кодом 255. Kubelet перезапустил контейнер согласно `restartPolicy: Always`. |
| Ошибка readiness | `Running`, готовность `1/1 → 0/1 → 1/1` | Нет, счётчик остался равен 0 | Новые запросы шли только на готовую реплику | После отключения готовности `/readyz` возвращал HTTP 503. После включения готовности Pod снова прошёл проверку. |
| Несуществующий образ | Новый Pod оставался `0/1`, сначала `ErrImagePull`, затем `ImagePullBackOff` | Нет, контейнер не запустился | Обе прежние реплики остались в работе | Реестр не нашёл тег `99.99.99`. Kubelet увеличивал паузу между попытками загрузки. После отката к `6.9.4` неудачный ReplicaSet уменьшился до нуля реплик. |

При ошибке readiness распределение запросов проверялось через Service. В остальных строках доступность оценена по состоянию реплик. Данных о каждом HTTP-запросе во время сбоев нет.

## Наблюдения при вызове `GET /panic`

| Показатель | До эксперимента | После восстановления |
|---|---|---|
| Имя Pod | `podinfo-fbbc7b49d-7fdm2` | `podinfo-fbbc7b49d-7fdm2` |
| UID Pod | `521f8907-4819-447e-a971-1812ea32fe4b` | Тот же UID |
| Состояние Pod (`STATUS`) | `Running` | `Running` |
| Готовность (`READY`) | `1/1` | `1/1` |
| Число перезапусков (`RESTARTS`) | 0 | 2 |
| Код завершения предыдущего процесса (`Exit Code`) | Завершений ещё не было | `255` |
| Готовые реплики за Service | 2 из 2 | 2 из 2 |

### Логи предыдущего запуска

Команда `kubectl logs -n dev podinfo-fbbc7b49d-7fdm2 --previous` показала последнюю запись перед завершением процесса.

```json
{"level":"info","ts":"2026-12-28T18:03:57.646Z","caller":"http/panic.go:14","msg":"Panic command received"}
```

### Причина сбоя и механизм восстановления

Обработчик `/panic` завершил процесс Podinfo. Kubelet обнаружил завершение и запустил контейнер заново внутри того же Pod. В событиях зафиксирована задержка перед повторным запуском (`BackOff`). После успешной проверки `/readyz` реплика снова стала готова принимать запросы.

## Диагностика и восстановление

Наблюдайте за Pod через `kubectl get pods -n dev -w`. В другом терминале выполните команды ниже. Для `--previous` выберите Pod с перезапусками.

```powershell
$pod = Read-Host "Имя Pod"
kubectl describe pod -n dev $pod
kubectl logs -n dev $pod --previous
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
kubectl get endpointslices -n dev -l kubernetes.io/service-name=podinfo-service -o yaml
kubectl get rs -n dev
kubectl rollout history deployment/podinfo -n dev
```

- **Удаление Pod.** Сравните имена до и после удаления. В событиях ReplicaSet найдите `SuccessfulCreate`. Проверьте восстановление двух готовых реплик.
- **Падение процесса.** При прямом пробросе к выбранному Pod на 8082 вызовите `curl.exe http://localhost:8082/panic`. Проверьте `Last State`, код выхода и счётчик перезапусков. Если проброс оборвался, запустите его заново.
- **Ошибка готовности.** Выполните `curl.exe -X POST http://localhost:8082/readyz/disable`. После трёх ошибок с интервалом 10 секунд проверьте `conditions.ready` в EndpointSlice. Восстановите готовность через `curl.exe -X POST http://localhost:8082/readyz/enable`. Для возврата в балансировку достаточно одной успешной проверки.
- **Неудачное обновление.** Событие `ErrImagePull` фиксирует ошибку загрузки, а `ImagePullBackOff` означает ожидание следующей попытки. В ревизии 3 реестр вернул `manifest unknown` для `99.99.99`. После отката появилась ревизия 4. При повторении сбоя проверьте историю и только при неудачном обновлении выполните `kubectl rollout undo deployment/podinfo -n dev`. Дождитесь `kubectl rollout status deployment/podinfo -n dev`. Перед следующим применением убедитесь, что в файле указан тег `6.9.4`.

## Остановка Minikube

Завершите наблюдение и пробросы портов через Ctrl+C. Команда `minikube stop` остановит локальный кластер. Для повторного запуска используйте `minikube start`. Чтобы удалить только ресурсы этого задания, при работающем кластере выполните `kubectl delete -f k8s/ --ignore-not-found` **только если Namespace dev выделен исключительно для этой работы**. Удаление Namespace затрагивает все его ресурсы.
