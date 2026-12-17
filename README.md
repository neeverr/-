# Автоматизация развёртывания веб-приложения и Reverse Proxy (Ansible)

Проект разворачивает контейнеризированное веб-приложение на сервере `web` (Docker) и настраивает обратный прокси на сервере `proxy` (Nginx + Jinja2) с последующей автоматической проверкой доступности по HTTP.

## Структура проекта
- `inventory.ini` — файл инвентаризации (создаётся на основе `inventory.example`, исключён из Git)
- `group_vars/all.yml` — общие переменные (`site_version`, `web_server_ip`, `web_server_port`)
- `roles/web` — установка Docker, генерация `index.html` из шаблона и запуск контейнера `nginx:alpine`
- `roles/proxy` — установка Nginx, генерация конфига из шаблона `.j2` с валидацией (`nginx -t`) и перезагрузкой через handler
- `playbook.yml` — главный сценарий развёртывания и HTTP-проверки (`uri`)

## Команды запуска

1. Подготовка файла инвентаризации:
   ```bash
   cp inventory.example inventory.ini
   ```
2. Стандартный запуск развёртывания:
   ```bash
   ansible-playbook -i inventory.ini playbook.yml
   ```
3. Запуск с переопределением версии сайта через командную строку (например, откат на `1.0.0`):
   ```bash
   ansible-playbook -i inventory.ini playbook.yml -e "site_version=1.0.0"
   ```
