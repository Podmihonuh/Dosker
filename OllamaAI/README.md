## Запуск Ollama в контейнере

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

> ### Можно выполнить один из нескольких вариантов

### Вариант 1. Ollama+phi4

Получить ollama:
```shell
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

![a](./{EB96AC5C-7F69-4D73-97C4-691C82015C1A}.png)
Запустите эту нейросеть и задайте ей вопрос: "Что ты можешь?"
```shell
docker exec -it ollama ollama run phi4
```
![b](./{978B915A-CD64-4B49-9A05-2E0A8F64150B}.png)
**Ужасы блокпост легаси**

выйти из командного режима нейросети:
```shell
/exit
```
и
```shell
/bye
```

[Если у вас нет ВПН, скачайте модель вручную](https://huggingface.co/bartowski/microsoft_Phi-4-mini-instruct-GGUF/blob/main/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf)

Скопируйте скачанный файл в папку `/tmp` внутри контейнера `ollama`:
```shell
# Если файл в ~/Downloads (английская версия):
docker cp ~/Downloads/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```
```shell
# ИЛИ если файл в ~/Загрузки (русская версия):
docker cp ~/Загрузки/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```
⚠️ *Замените имя файла на то, которое вы фактически скачали.*

Войдите в контейнер:
```shell
docker exec -it ollama /bin/bash
```
Создайте файл Modelfile:
```shell
cat > /tmp/Modelfile << 'EOF'
FROM /tmp/light-model.gguf

SYSTEM """You are Phi-4-mini, a helpful AI assistant."""

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 16384

TEMPLATE """<|system|>
{{ .System }}<|end|>
<|user|>
{{ .Prompt }}<|end|>
<|assistant|>
{{ .Response }}<|end|>"""
EOF
```
Создайте модель в Ollama:
```shell
ollama create phi4-mini-custom -f /tmp/Modelfile
```
Проверка доступных моделей:
```shell
docker exec -it ollama ollama list
```
Запустите модель
```shell
docker exec -it ollama ollama run phi4-mini-custom
```
Появится чат диалога с нейросетью, в котором вы зададите вопрос:
```text
What can you do?
```
или по-русски:
```
Ты умеешь по-русски?
```
выйти из диалога:
```shell
/exit
```
и
```shell
/bye
```

---

> А дальше у меня всё залагало и я ничего больше не могу сделать поэтому только до этого момента...
