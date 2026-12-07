##   Здесь будет Alt Linux в Docker

- > ## Для выполнения используйте WSL или любой другой Linux!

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
Или так удалить все учебные контейнеры (включая запущенные — принудительно):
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
## Загрузка Alt в Docker
Загрузить готовый образ Alt
```shell
docker pull alt:sisyphus
```
![a](./{9FB2E096-4D83-4B64-9BE3-40CA0D3C839A}.png)
Запустить и использовать
```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```
Установить приложение Fastfetch в контейнере
```shell
apt-get update && apt-get install fastfetch
```
![b](./{10DF33E5-1989-4734-B62F-9FB8E1AAD671}.png)
Запустить Fastfetch
```shell
fastfetch
```
![c](./{4C0D0935-D5BE-4F24-AB18-4B1E04EB2D3C}.png)
Выйти из контейнера с Alt
```shell
exit
```