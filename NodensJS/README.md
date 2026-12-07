## Node.js для JavaScript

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

### 2. Получение образа, создание и запуск контейнера с Node.js

Запустить **Node.js REPL**:
```shell
docker run -it --rm node:alpine node
```
![a](./{19194BCA-B867-44FA-A7BD-EE7C357411F4}.png)
И запустить скрипт:
```shell
console.log('Hello from Docker!');
```
Для выхода из консоли:
```shell
.exit
```
или сразу всё вместе:
```shell
docker run --rm node:alpine node -e "console.log('Hello')"
```

![b](./{B167B2F8-6E91-403F-8A78-65B2599B627C}.png)