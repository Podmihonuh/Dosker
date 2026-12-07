## Metasploitable2 docker

- > ## Для выполнения используйте WSL или любой другой Linux или Mac!

```text
Metasploitable2 — специально уязвимая виртуальная машина Linux, созданная проектом Metasploit. Предназначена для использования в качестве среды обучения и тестирования для специалистов и энтузиастов в области безопасности, чтобы практиковать навыки взлома и пентеста.
```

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

### 2. Получение образа, создание контейнера и его запуск

Получить Docker-образ (image):
```shell
docker pull tleemcjr/metasploitable2
```
![a](./{55C47AA5-1BAD-42CB-B4E2-0B7E292D35B9}.png)
Cоздать и запустить контейнер, войти в него:
```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```
![b](./{14B7D83F-E2BB-42A9-9483-75441CC0C1D0}.png)

ВСЙО ОКЭЙ

### 3. Управление контейнером и его образом

Остановить контейнер и выйти из него:
```shell
exit
```
Удалить контейнер:
```shell
docker rm metasploitable2
```
Удалить образ:
```shell
docker rmi tleemcjr/metasploitable2
```

[Metasploitable2 на Docker hub](https://hub.docker.com/r/tleemcjr/metasploitable2#!)
