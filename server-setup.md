## 9. Контейнеризация

- **Способ установки Docker Engine:** официальный репозиторий Docker (docker-ce, docker-ce-cli, containerd.io, docker-buildx-plugin, docker-compose-plugin).
- **Версия Docker:** 27.x (или какая у тебя установилась, можно посмотреть командой `docker version`).
- **Участники группы docker:** пользователь `devops`.
- **Расположение проекта на сервере:** `/home/devops/app`.
- **Расположение файла .env и его права:** `/home/devops/app/.env`, права `600` (владелец `devops`).
- **Публикуемые порты и адреса:** приложение доступно на `127.0.0.1:5000` (только локально). Порт СУБД (5432) не публикуется.
- **Именованные тома:** `app_db_data` (для хранения данных PostgreSQL).
- **Конфигурация обратного прокси-сервера:** Nginx настроен на перенаправление запросов с `https://devops.local/app/` на `http://127.0.0.1:5000/`.
## 10. Ansible

- **Расположение проекта:** `ansible/` в корне репозитория.
- **Управляющий и управляемый узлы:** Управляющий — WSL (Ubuntu), управляемый — VM `devops-vm` (Ubuntu 24.04).
- **Inventory:** 
  - `inventory/bootstrap.ini` — первичный доступ по паролю (`student`).
  - `inventory/prod.ini` — повторный доступ по ключу (`devops`).
- **Учётные записи:** `student` (bootstrap), `devops` (автоматизация).
- **Роли и их ответственность:**
  - `base` — установка Docker.
  - `ssh` — создание пользователя `devops`, ключи, безопасность.
  - `nginx` — reverse proxy.
  - `app` — запуск контейнера приложения.
- **Адрес образа GHCR:** `ghcr.io/rlnyzz/devops-ci-app`.
- **Полный SHA:** `ТУТ_ТВОЙ_ПОЛНЫЙ_SHA_ИЗ_10_ПРАКТИКИ`.
- **Порт контейнера:** `127.0.0.1:5000:5000`.
- **Health endpoint:** `/health`.
- **Команды первичного запуска:** `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`.
- **Команда повторного запуска:** `ansible-playbook -i inventory/prod.ini site.yml`.
- **Команда read-only аудита:** `ansible-playbook -i inventory/prod.ini verify.yml`.
