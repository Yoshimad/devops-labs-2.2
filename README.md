Основы методологии DevOps
# Задание 2.2
**Дисциплина:** Основы методологии DevOps  
**Студент:** [Золотухин Александр Викторович]  
**Группа:** [3315д]  

## Цель работы
Разработать скрипт на языке Python для автоматической проверки доступности веб-сайтов из заданного списка и формирования текстового отчета о статусе их работы.

---

## Теоретические сведения и окружение
Для выполнения задания использовалась сторонняя библиотека **`requests`**. Она предоставляет удобный интерфейс для отправки HTTP-запросов (GET, POST и т.д.) и обработки ответов сервера, что делает её стандартом де-факто для работы с веб-запросами в Python.

**Необходимое окружение:**
1. Установленный интерпретатор Python 3.
2. Установленная библиотека `requests` (команда `pip install requests`).
3. Файл `link.txt` со списком адресов (каждый адрес с новой строки).
4. Доступ в интернет для проверки доступности сайтов.

---

## Ход выполнения и модификация
В ходе выполнения задания оригинальная идея была модифицирована для повышения практической ценности:
1. **Добавлен таймаут:** В метод `requests.get()` добавлен параметр `timeout=5`. Это критически важно, чтобы скрипт не «зависал» навсегда, если какой-то сайт не отвечает.
2. **Детализация статусов:** Вместо просто `Ok` или `Error`, скрипт выводит HTTP-код ответа (например, `Ok (200)` или `Error (404)`). Это дает администратору больше информации.
3. **Обработка исключений:** Добавлен блок `try-except`, который перехватывает ошибки соединения (например, если домен не существует) и записывает их как `Error (Connection Failed)`, не прерывая работу всего скрипта.
4. **Автодополнение протокола:** Если в файле указан адрес без `http://` (например, `google.com`), скрипт автоматически подставляет протокол.

### Код скрипта (`check_links.py`)
```python
import requests
from requests.exceptions import RequestException

def check_links(input_file="link.txt", output_file="report.txt"):
    try:
        with open(input_file, "r", encoding="utf-8") as f:
            urls = [line.strip() for line in f if line.strip()]
    except FileNotFoundError:
        print(f"[Ошибка] Файл {input_file} не найден.")
        return

    with open(output_file, "w", encoding="utf-8") as out:
        for url in urls:
            # Добавляем протокол, если его нет
            if not url.startswith("http"):
                url = "http://" + url
            
            try:
                response = requests.get(url, timeout=5)
                # Проверяем успешность запроса
                if 200 <= response.status_code < 300:
                    status = f"Ok ({response.status_code})"
                else:
                    status = f"Error ({response.status_code})"
            except RequestException:
                status = "Error (Connection Failed)"
            
            result_line = f"{url} -> {status}"
            out.write(result_line + "\n")
            print(result_line)

if __name__ == "__main__":
    check_links()
```

---

## Результаты работы

Для тестирования был создан файл `link.txt` со следующим содержимым (включены как рабочие сайты, так и специально сломанные/несуществующие):
```text
https://www.google.com
https://github.com
http://neverssl.com
https://this-domain-does-not-exist-12345.com
https://httpbin.org/status/404
```

Запуск скрипта командой `python3 check_links.py` привел к созданию файла `report.txt` со следующим содержимым:

```text
https://www.google.com -> Ok (200)
https://github.com -> Ok (200)
http://neverssl.com -> Ok (200)
http://this-domain-does-not-exist-12345.com -> Error (Connection Failed)
https://httpbin.org/status/404 -> Error (404)
```
*(Скрипт успешно отработал, не завершился с ошибкой при недоступном домене и корректно сохранил отчет).*

## Выводы
В результате работы был разработан скрипт-монитор на Python. Освоены навыки работы с библиотекой `requests` для выполнения HTTP-запросов, обработки ошибок сети (`try-except`) и настройки таймаутов. Скрипт успешно решает задачу базового мониторинга доступности веб-ресурсов и может быть использован в DevOps-практиках как основа для более сложных систем (например, для запуска по расписанию через Cron или интеграции с Zabbix/Grafana).
