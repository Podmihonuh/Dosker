# Welcome To Docker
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
Или так удалить все контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очистить все ненужные тома:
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

## 2. Перед созданием проекта убедитесь, что порт 8088 не занят другим приложением!

Проверить порт 8088 для Linux/Mac/WSL:
```shell
# Проверьте, занят ли порт
netstat -tuln | grep :8088
```
Проверить порт 8088 для Windows:
```shell
netstat -aon | findstr :8088
```
## 3. Загрузить образ, создать и запустить контейнер

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```
Проверка: открыть http://localhost:8088 в браузере

![ye]({6AC9D269-7489-4115-A87C-36112F01B5C1}.png)

Зайти в контейнер
```shell
docker exec -it welcome-to-docker /bin/sh
```
Повыполнять разные команды:

Показать ин-фу по ОС
```shell
uname -a
```
```shell
cat /etc/os-release
```
Диспетчер ресурсов
```shell
top
```
```shell
tree
```
Обновить источники приложений
```shell
apk update && apk upgrade
```
Установить приложение и запустить приложение
```shell
apk add fastfetch && fastfetch
```
![yu]({143A4A1E-AC89-4631-81FE-0452FEB4A898}.png)







