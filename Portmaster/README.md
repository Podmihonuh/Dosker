## Portainer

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

### 2. Вариант с томами (с сохранением данных)

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```

![a](./{2E211787-61C5-4103-84C6-49EB47DF94C2}.png)

[Подключиться через браузер по http://localhost:9000/](http://localhost:9000/)

![b](./{62EA0EBE-2DF9-43EE-8520-5292F76D93ED}.png)

Создайте пароль администратора (>= 12 символов) и войдите в админ-панель и в ней нажать кнопку **Home** чтобы сделать скриншот панели.

Чтобы получить **токен** для создания пользвателя, смотрите лог этого контейнера:
```shell
docker logs portainer
```
![c](./{EFD64419-08E8-4B70-86B1-BAD834F109F5}.png)

**В моей версии выдаёт ошибку или же не правильно вставил токен но он должен работать**

![d](./{FDB53315-E933-4FC3-8B7F-B786F899BC1F}.png)

Альтернатива: без токена
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest \
  --no-setup-token
```
Если не появляется окно создания пароля, то выполните сл.действия:
- `docker run --rm -v portainer_data:/data portainer/helper-reset-password`
- Скопируйте логин и пароль после строки "Use the following password to login:"
