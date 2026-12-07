# Ansible roles + CI laboratory

Проект для двух серверов:
- MAIN / control node: `77.106.71.24`
- WEB / managed node: `77.106.71.23`

## Что делает проект

Ansible Role `nginx` устанавливает Nginx на WEB, создаёт виртуальные хосты из списка `sites`, генерирует конфигурации и стартовые страницы из Jinja2-шаблонов.

По умолчанию используются тестовые имена:
- `mehmat.test`
- `fizfak.test`
- `etis.test`

## GitHub Actions

В `.github/workflows/` находятся:
- `devops_course_pipeline.yml` — базовый workflow: echo, uptime, pwd, whoami.
- `lint.yml` — Ansible Lint и проверка синтаксиса Playbook.
