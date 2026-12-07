# Nginx

### 1. Проверить Docker

Получить версию установленного у вас Docker
```shell
docker version
```

![a](./{B4C921E1-40A5-4E7D-9051-E7B3E09C6B6E}.png)

### 2. Подготовка Docker (чтобы начать работать с "чистого листа")

1. Остановить все запущенные контейнеры
1. Удалить все остановленные контейнеры
1. Удалить все неиспользуемые образы

- Следует убедиться, нет ли у вас уже установленных и запущенных контейнеров:
```shell
docker ps -a
```
- Если есть, то лучше их остановить:
```shell
docker stop $(docker ps -q)
```
- Если остановленные контейнеры не нужно, то удалить их:
```shell
docker container prune
```
или
```shell
docker container prune $(docker ps -q)
```
- Ещё раз убедиться, что нет лишних контейнеров:
```shell
docker ps -a
```
![скриншот вывода](./{7A1779C7-505F-4381-A597-F3B341EDA489}.png)

- Опционально можно удалить ненужные образы. Показать текущие образы:
```shell
docker images
```
Удалить все ненужные образы
```shell
docker image prune -a
```
или
```shell
docker rmi $(docker images -q)
```

### 3. Получение готового образа Nginx

1. Поиск и получение готового образа на Docker Hub
1. Создание и запуск контейнера из полученного образа
1. Проверка состояния приложения из Docker-контейнера
1. Управление контейнером

Найти нужный образ на **Docker Hub**
```shell
docker search nginx
```
![Скрин вывода поиска по слову nginx](./{380CA796-DB76-4AA6-9A9C-E7939E742170}.png)

Так же готовый образ можно искать в **Docker Desktop**

Получить, создать и запустить Nginx
```shell
docker run -d --name my-nginx -p 81:80 nginx
```
`docker run` объединяет команды `docker pull`, `docker create` и `docker start`

Если запуск контейнера не удался, то проверьте уже созданные контейнеры с таким именем у себя
```shell
docker ps -a
```

Показать загруженный на ваш компьютер образ
```shell
docker images
```
![Тут нужен скриншот вывода](./{6DC97AE7-FC6F-4112-BBF4-901891B97113}.png)

Показать работающий Nginx

Способ 1
```shell
curl http://localhost:81/
```

Способ 2 - [Открыть в браузере приложение по адресу http://localhost:81/](http://localhost:81/)

![Скрин nginx в браузере](./{7D7E0EA4-D08D-40CF-AB04-098677923961}.png)

Опционально, если нужно только получить готовый образ, без создания и запуска контейнера, то
```shell
docker pull nginx
```
Получить информацию по загруженному образу:
```shell
docker inspect nginx
```
![Тут нужен скриншот вывода](./{1CB37FD6-9518-4E66-948C-2559E2ED3DD4}.png)

При необходимости остановить контейнер с таким именем:
```shell
docker stop my-nginx
```
Проверьте остановленное приложение в браузере по тому же адресу, обновив страницу по `Ctrl+R` или `F5`

Перезапустить контейнер по имени
```shell
docker restart my-nginx
```
Перезапустить контейнер по его **id**
```shell
docker restart id_контейнера
```
Перед удалением нужно остановить указанный контейнер
```shell
docker stop my-nginx
```

Опционально можно удалить выбранный контейнер по его имени
```shell
docker rm my-nginx
```
Если нужно создать ещё один контейнер из этого образа, то:
```shell
docker run -d --name nginx-my -p 82:80 nginx
```
изменены имя и порт приложения.
```shell
docker ps -a
```

[Открыть в браузере приложение из 2-го контейнера по адресу http://localhost:82/](http://localhost:82/)

Получить id образа
```shell
docker images
```

### 4. Проверить работу контейнера

Показать наличие загруженного файла образа
```shell
docker images
```

Показать только запущенные контейнеры
```shell
docker ps
```
или показать все контейнеры (в т.ч. остановленные)
```shell
docker ps -a
```
![Скрин контейнера](./{7A1779C7-505F-4381-A597-F3B341EDA489}.png)

> Из одного образа можно получить несколько контейнеров!

### 5. Управление контейнером

#### Мониторинг контейнеров

Показать состояние всех контейнеров
```shell
docker ps -a
```

Показать подробности о контейнере
```shell
docker inspect my-nginx
```
![Тут нужен скриншот вывода](./{1F4DE9A9-B478-44F9-9EA4-13223A441D0D}.png)

Запустить мониторинг контейнеров
```shell
docker stats
```
![](./{E7187EAD-4179-4194-B57E-87E8E3092021}.png)

> Выйти из мониторинга контейнеров можно по `Ctrl+C`

Получить лог контейнера
```shell
docker logs my-nginx
```
![Тут нужен скриншот вывода](./{CCA182CF-6318-4C76-B060-AE651C460175}.png)

Показать логи в режиме ожидания
```shell
docker logs -f my-nginx
```
> Выйти из логов в режиме ожидания можно по `Ctrl+C`

#### Управление контейнером

Остановить контейнер
```shell
docker stop my-nginx
```
Снова запустить контейнер
```shell
docker start my-nginx
```
Перезапустить контейнер
```shell
docker restart my-nginx
```
Зайти в контейнер
```shell
docker exec -it my-nginx bash
```
Внутри контейнера можно повыполнять некоторые команды Linux

Получить информацию об ОС контейнера:
```shell
uname -a
```
![](img/uname.png)

Получить больше информации об ОС контейнера
```shell
cat /etc/os-release
```
![](img/os_release.png)

Установить **Fastfetch**
```shell
apt update && apt install -y fastfetch
```
> apt update - обновит списки источников приложений, apt install - установит указанное приложение
Запустить **Fastfetch**
```shell
fastfetch
```
![Вывод команды fastfetch]({7F9C2BE5-7C77-4FDF-89B4-DB70DFCCFEA0}.png)

Можно установить ещё несколько приложений внутри Docker-контейнера:
```shell
apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro
```
> На все вопросы ответьте `1` и `Enter`

и позапускать их отдельно друг от друга:
```shell
htop
```

> Выйти из `htop` можно по **Q**

```shell
cmatrix
```

> Выйти из `cmatrix` можно по **Q**

```shell
cacafire
```
> Выйти из `cmatrix` можно по **Ctrl+C**

```shell
hollywood
```

> Выйти из `hollywood` можно по `Ctrl-C`

Выйти из контейнера можно командой `exit`

Отредактировать текст страницы приветствия **Nginx** (Находится в разработке!)

Если вы случайно вышли из контейнера, то снова выполните вход:
```shell
docker exec -it my-nginx /bin/bash
```
Открыть файл `index.html` для редактирования содержимого
```shell
micro /usr/share/nginx/html/index.html
```
Файл index.html
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Приветственная страница index.html</title>
</head>
<body>
    <h1>Привет из контейнера index.html! 🐳</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```
отредайтируйте и сохраните по `Ctrl+S` и выйти из режима редактирования по `Ctrl+Q` или `F4`

![cd](./{2CB6F2D3-C714-4EED-B02F-DB8C7D2839CF}.png)
**redacted by AI**

[Проверить изменения на открытой странице >>](http://localhost:82/)

Выйти из контейнера:
```shell
exit
```
Остановить все запущенные контейнеры
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные контейнеры
```shell
docker container prune $(docker ps -q)
```
Удалить все образы
```shell
docker rmi $(docker images -q)
```
Или удалить по `id` нужный образ
```shell
docker rmi id_образа
```
