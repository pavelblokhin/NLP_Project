# Отчет по HW3

## Тесты

В проект добавлен набор unit и интеграционных тестов, покрывающий ключевые части приложения.

- `tests/unit/test_hh_parser.py`  
  Проверены:
  - парсинг стандартной карточки вакансии из выдачи HH;
  - fallback-парсинг по обычным ссылкам при изменении верстки;
  - корректное "перемешивание" вакансий между запросами (`_interleave_listing_batches`) для балансировки выдачи.

- `tests/unit/test_interview_fsm.py`  
  Проверена логика конечного автомата интервью: корректный старт, пошаговые переходы и завершение на финальном этапе.

- `tests/unit/test_matching_service.py`  
  Проверена базовая работа матчинга: построение индекса, вызов рекомендации и возврат ранжированного результата.

- `tests/unit/test_matching_explainability.py`  
  Проверено формирование explainability-блока для рекомендаций: наличие `reasons`, `matched_skills` и ожидаемых совпадений по навыкам.

- `tests/unit/test_vacancy_service.py`  
  Проверено сохранение вакансии с отсутствующей датой публикации: fallback к текущей дате.

- `tests/unit/test_llm_contracts.py`  
  Проверены контракт и структура данных для генерации резюме/skill gaps, а также нормализация вложенных полей в удобный формат.

- `tests/integration/test_api_flow.py`  
  Реализован интеграционный сценарий "end-to-end":
  1) старт интервью,  
  2) последовательная отправка ответов,  
  3) генерация резюме,  
  4) подбор вакансий с explainability.  
  Дополнительно проверен endpoint `/metrics` и наличие Prometheus-метрики в ответе.

---

## Мониторинги

Реализован базовы мониторинг backend-сервиса через Prometheus + Grafana.

- `monitoring/prometheus.yml`  
  Настроен сбор метрик с backend (`/metrics`, target `backend:8000`) с интервалом 15 секунд.

- `monitoring/grafana/provisioning/datasources/prometheus.yml`  
  Добавлен автопровижининг datasource Prometheus (по умолчанию).

- `monitoring/grafana/provisioning/dashboards/dashboards.yml`  
  Настроен автоподхват dashboard-файлов при старте Grafana.

- `monitoring/grafana/dashboards/hr-assistant-overview.json`  
  Подготовлен рабочий дашборд:
  - Requests per second by path;
  - P95 latency by path;
  - Server error ratio (5xx);
  - Request rate by status.

- Также каждый шаг в флоу пользователя обложен базовым логированием

Итог: после запуска стека метрики доступны в Prometheus, а ключевые операционные графики сразу доступны в Grafana без ручной настройки.

---

## Деплоймент

Подготовлена контейнеризация бэкенда, бота и окружения мониторинга.

- `Dockerfile`:
  - базовый образ `python:3.9-slim`;
  - установка зависимостей из `requirements.txt`;
  - копирование проекта в контейнер;
  - запуск backend через `uvicorn` (`app.main:app`).

- `docker-compose.yml`:
  - сервис `backend` с healthcheck (`/healthz`), пробросом порта `8000` и `restart: unless-stopped`;
  - сервис `bot`, зависящий от health backend, с запуском `app.bot.telegram_app`;
  - общий volume `./data:/app/data` для сохранения данных;
  - сервисы мониторинга:
    - `prometheus` на `9090`;
    - `grafana` на `3000` с pre-provisioned конфигами и дашбордами.

Итог: проект запускается как единый стек, включая опциональный мониторинг.

---

## Локальный запуск на MacOS

Для локального запуска без Docker добавлена автоматизация через `launchd`.

- Шаблоны сервисов:
  - `launchd/com.hr.backend.plist.template`
  - `launchd/com.hr.bot.plist.template`

Оба сервиса настроены на:
- автозапуск при входе в систему (`RunAtLoad`);
- авто-перезапуск при падении (`KeepAlive`);
- запись логов в директорию `logs/`.

- Скрипты управления:
  - `scripts/install_launchd_services.sh`  
    Рендерит шаблоны (`__PROJECT_ROOT__`, `__PYTHON_BIN__`), устанавливает plist в `~/Library/LaunchAgents`, перезагружает сервисы.
  - `scripts/local_services.sh`  
    Единая точка управления: `install | start | stop | restart | status | logs`.

Итог: реализован удобный локальный эксплуатационный режим для macOS без Docker.

---

## CI/CD

Подготовлены quality-gates и стандарты проверки кода:

- `pyproject.toml`:
  - конфигурация `ruff` (линтер + import checks, target Python 3.9);
- `mypy.ini`:
  - базовая статическая типизация для `app`;
- в `README.md` зафиксирован набор команд для пайплайна проверок:
  - `python3 -m pytest -q`
  - `python3 -m ruff check .`
  - `python3 -m mypy app`

Это уже позволяет запускать единый предрелизный quality-проход локально или в любой CI-системе.

---

## Итог 

По HW3 реализованы эксплуатационные и инженерные контуры проекта:
- тестовая база (unit + integration);
- мониторинги (Prometheus + Grafana, логгер);
- контейнерный запуск и оркестрация (Docker Compose);
- локальная service-эксплуатация на macOS (`launchd`);
- подготовка к CI/CD через набор quality-check инструментов и команд.
