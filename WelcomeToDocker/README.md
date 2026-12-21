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

![1](./{A7085223-D55B-4516-BAA8-7B5D2FC3A679}.png)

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

![0](./{20965A8C-8EAE-41FC-9A34-3830CD97EB22}.png)

Обновить источники приложений
```shell
apk update && apk upgrade
```

![3](./{F508AA1D-5AB1-4923-ACF0-AD78673E428F}.png)
![4](./{532EFB66-0A73-45D4-A5F2-D3D70F4FDE1A}.png)

Установить приложение и запустить приложение
```shell
apk add fastfetch && fastfetch
```
![yu]({143A4A1E-AC89-4631-81FE-0452FEB4A898}.png)







