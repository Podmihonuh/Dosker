## LibreDB Studio

**LibreDB Studio** — это открытая (MIT-лицензия) веб-IDE для работы с базами данных, которая разворачивается как контейнер Docker рядом с самой базой, а не на машине разработчика. По сути, это «браузерный DataGrip/DBeaver» — единая точка входа для запросов, визуализации и администрирования.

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

### 2. Создание и запуск LibreDB Studio

```shell
docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest
```
в консоле вы увидите сгенерированные автоматически e-mail и пароль, которые введёте в Sing In интерфейса приложения в [браузере http://localhost:3000](http://localhost:3000)

![a](./{3338B62A-DF7D-4803-B532-66FA527DA6FE}.png)

или (альтерантива) с заданными заранее e-mail и пароль (Git-Bash/Linux/WSL 2.0/Mac):
```shell
docker run -d \
  --name libredb-studio \
  -p 3000:3000 \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=YourStrongPassword \
  -e JWT_SECRET=your-random-32-char-secret-string \
  ghcr.io/libredb/libredb-studio:latest
```
где `admin@example.com` и `YourStrongPassword` ваши email и пароль

[Открыть в браузере http://localhost:3000](http://localhost:3000)

![b](./{713ECC38-9B24-4E3C-9448-869D9A9B9CB1}.png)
![c](./{F8562BFD-DFB9-4334-A5B3-967F9BB618D0}.png)

**ЭХ ПЛИНЪ(((**

Чтобы выйти из проекта в консоле, выполните `Ctrl+C`

### 3. Удалить проект

Получаем имя, не одно имя, а все прям
```shell
docker ps -a
```
![d](./{98D91B32-DA93-46D1-9CCE-F8E89C3ED2A6}.png)
останавливаем его, если запущен
```shell
docker stop имя_контейнера
```
удаляем контейнер
```shell
docker rm имя_контейнера
```
получаем имя образа
```shell
docker images
```
и удаляем
```shell
docker image rm ghcr.io/libredb/libredb-studio:latest
```
![e](./{33BA73BA-8E1C-4849-907A-75AE39E208B4}.png)