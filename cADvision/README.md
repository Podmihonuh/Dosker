## cAdvisor (мониторинг контейнеров)

- > ## Для выполнения используйте WSL или любой другой Linux или Mac!

### 1. Подготовка

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```
> **Prune** — удаляйте ненужные контейнеры, чтобы не засорять ваш Docker!

Или так удалить все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```

Опционально: можно удалить образы и кеш сборок в Docker

Удаление всех образов
```shell
docker image prune -a
```
Очистить кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Опционально: мониторинг Docker контейнеров

- > Перед созданием контейнера убедитесь, что порт `8082` не занят другим приложением!
- > Перед созданием контейнера лучше остановить другие запущенные контейнеры!

Проверить порт `8089` для **Linux/Mac/WSL**:
```shell
# Проверьте, занят ли порт
netstat -tuln | grep :8089
```

![a](./{FF63CC7D-529F-483C-914D-5F0691BACEC9}.png)
> Если эта команда ничего не возвращает или не пишет, то порт свободен

Проверить порт `8089` для **Windows**:
```shell
netstat -aon | findstr :8089
```

### 3. Загрузка, создание и запуск контейнера с **cAdvisor** в **Windows  Powershell**:

**Git-Bash/WSL/LINUX/MAC**:
```shell
docker run -d \
  --volume=//:/rootfs:ro \
  --volume=//var/run:/var/run:ro \
  --volume=//sys:/sys:ro \
  --volume=//var/lib/docker/:/var/lib/docker:ro \
  --volume=//dev/disk/:/dev/disk:ro \
  --publish=8089:8080 \
  --name=cadvisor \
  --privileged \
  --device=//dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```
![b](./{D608FF92-1388-4DBA-A78D-F1AAD250D3C3}.png)
**Сначала вышла такая ошибка но я решил проблему -**

![c](./{8B7389E4-9A07-48F6-AC67-1871F2FCE9CA}.png)

[В браузере - http://localhost:8089](http://localhost:8089)

![d](./{3D9FF57F-00CD-4EAA-899E-48495FC017B1}.png)
