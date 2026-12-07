## Python для запуска скриптов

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

### 2. Создание проекта

1. Создайте **Python** скрипт в папке `my_python_script`

создать каталог и перейти в него:
```shell
mkdir my_python_script && cd my_python_script
```

![a](./{D5D2D2A4-758D-473C-9952-FA22A114699E}.png)
создать скрипт:
```shell
echo "print('Hello from Python in Docker')" > script.py
```
2. Запустите скрипт в контейнере с **Python**

```shell
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
```
3. Интерактивный **Python** (опционально) - можете повыполенять операторы Python в CLI
```shell
docker run -it --rm python:alpine python
```
выйти из контейнера по `exit`

![b](./{039AC09C-B5CB-49AA-85C6-C596A702C17C}.png)
