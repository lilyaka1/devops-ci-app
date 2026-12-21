mkdir -p docs

cat > docs/server-setup.md <<'EOF'
## 10. Ansible

### Расположение проекта

Проект Ansible находится в каталоге `ansible/` репозитория `devops-ci-app`.

### Узлы

- Управляющий узел: MacBook с установленным Ansible.
- Управляемый узел: Ubuntu Server VM.
- IP-адрес VM: `192.168.64.3`.
- SSH-порт: `22`.

### Inventory и учётные записи

Используются два inventory-файла:

- `inventory/bootstrap.ini` — первичное подключение к VM под пользователем `devops_vm`.
- `inventory/prod.ini` — последующее подключение под пользователем `devops` с SSH-ключом.

Закрытый SSH-ключ и пароли в документации не хранятся.

### Роли

- `base` — установка необходимых системных пакетов и Docker Engine.
- `ssh` — создание пользователя `devops`, настройка доступа по SSH-ключу и базовое усиление безопасности SSH.
- `nginx` — установка и настройка Nginx в качестве reverse proxy.
- `app` — загрузка образа приложения, запуск Docker-контейнера и проверка его доступности.

### Образ приложения

- GHCR: `ghcr.io/lilyaka1/devops-ci-app`
- Зафиксированный SHA: `bf5f1fa8c12568a047ac528534828ec4370008eb`
- Имя контейнера: `devops-ci-app`
- Внутренний порт приложения: `5000`
- Порт на хосте: `127.0.0.1:5000`
- Health endpoint: `/health`
- Проверка через Nginx: `http://192.168.64.3/health`

### Запуск Ansible

Из каталога `ansible/`:

Первичное развёртывание и настройка:

```bash
ansible-playbook -i inventory/prod.ini site.yml
