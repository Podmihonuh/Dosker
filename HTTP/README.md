## HTTP-сервер для раздачи файлов

- > ## Для выполнения используйте WSL или любой другой Linux или Mac!

***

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

### 2. Создание каталога и файла проекта

1. Создайте каталог `HTTPserver`
```shell
mkdir HTTPserver && cd HTTPserver
```
2. Создайте тестовый файл в каталоге `HTTPserver`
```shell
echo "Hello from HTTP server" > test.txt
```
3. Запустите простой HTTP сервер

в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```

![a](./{F0CB0FA6-1596-43A8-9829-CBA0EC8A6475}.png)
4. Проверьте
```shell
curl http://localhost:8082/test.txt
```
![b](./{B3704944-B918-43D9-8952-F03D20138849}.png)