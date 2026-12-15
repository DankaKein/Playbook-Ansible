# Playbook-Ansible

Учебный проект по Ansible: настройка инвентаризации и плейбуки для установки
Nginx, установки и удаления Git, а также настраиваемый сайт Nginx через
шаблоны Jinja2.

## Структура репозитория

    Playbook-Ansible/
    ├── ansible.cfg
    ├── inventory.ini
    ├── playbook.yml
    ├── install-git.yml
    ├── remove-git.yml
    ├── site.yml
    ├── templates/
    │   ├── index.html.j2
    │   └── nginx-site.conf.j2
    └── README.md

## Требования

- Управляющая машина с Ansible (Linux, WSL2 или контейнер).
- Один или два Ubuntu-сервера с доступом по SSH.
- Пользователь SSH имеет право выполнять команды через `sudo`.
- Если `sudo` требует пароль — запуск выполняется с флагом `-K`.
  Пароль в файлах репозитория не хранится.
- Перед запуском `site.yml` Nginx должен быть установлен: сначала
  выполните `playbook.yml`.

## Инвентаризация

Файл `inventory.ini`:

- `localhost` — локальное подключение, попадает в группу `ungrouped`.
- `web1` — группа `staging`, SSH-пользователь `ubuntu`.
- `web2` — группа `production`, SSH-пользователь `admin`.
- `webservers` — родительская группа для `staging` и `production`.

IP-адреса и имена пользователей указаны только в `inventory.ini`.
В плейбуках используются только имена групп и хостов.

### Проверка инвентаризации

    ansible-inventory -i inventory.ini --graph
    ansible webservers -i inventory.ini -m ping
    ansible staging -i inventory.ini -m ping
    ansible webservers -i inventory.ini -m ping --limit web2
    ansible localhost -i inventory.ini -m ping

Ожидаемый результат:

- `--graph` показывает `webservers` → `staging` (`web1`) и `production` (`web2`),
  а `localhost` — в `ungrouped`.
- `webservers -m ping` — отвечают оба сервера (`pong`, `SUCCESS`).
- `staging -m ping` — отвечает только `web1`.
- `webservers -m ping --limit web2` — отвечает только `web2`.
- `localhost -m ping` — локальный `pong`.

## Плейбуки

### `playbook.yml` — установка и запуск Nginx

Задачи:

1. `ansible.builtin.apt` — установка `nginx`:
   `state: present`, `update_cache: true`, `cache_valid_time: 3600`.
2. `ansible.builtin.service` — служба `nginx`:
   `state: started`, `enabled: true`.

`become: true` задан на уровне сценария.

Запуск:

    ansible-playbook playbook.yml -K

Проверка на сервере:

    nginx -v
    systemctl is-active nginx

Ожидаемый результат:

- `nginx -v` выводит версию, например `nginx version: nginx/1.18.0 (Ubuntu)`.
- `systemctl is-active nginx` выводит `active`.

Повторный запуск сразу (кэш apt ещё действителен):

    ansible-playbook playbook.yml -K

Ожидаемый результат:

- Обе задачи `ok`, в итоговой строке `changed=0`.

### `install-git.yml` — установка Git

Запуск:

    ansible-playbook install-git.yml -K

Проверка на сервере:

    git --version

Ожидаемый результат:

- Выводит версию, например `git version 2.34.1`.

### `remove-git.yml` — удаление Git

Задача: `ansible.builtin.apt` с `name: git`, `state: absent`.

Запуск:

    ansible-playbook remove-git.yml -K

Проверка на сервере:

    git --version
    systemctl is-active nginx

Ожидаемый результат:

- `git --version` — `command not found`.
- `systemctl is-active nginx` — по-прежнему `active`.

Повторный запуск удаления:

    ansible-playbook remove-git.yml -K

Ожидаемый результат:

- Пакет уже отсутствует, в итоговой строке `changed=0`.

### `site.yml` — настраиваемый сайт Nginx

Плейбук создаёт каталог сайта, HTML-страницу и конфиг Nginx по значениям
переменных `app_name`, `root_dir`, `nginx_port`, затем перечитывает Nginx.

Переменные в плейбуке:

```yaml
vars:
  app_name: "mysite"
  root_dir: "/var/www/mysite"
  nginx_port: 8080
```

Задачи:

1. `ansible.builtin.file` — создание каталога `{{ root_dir }}` со `state: directory`.
2. `ansible.builtin.template` — запись `index.html` из `templates/index.html.j2`.
3. `ansible.builtin.template` — запись конфига `/etc/nginx/conf.d/site.conf`
   из `templates/nginx-site.conf.j2`.
4. `ansible.builtin.service` — перечитывание Nginx со `state: reloaded`.

Перечитывание сделано **обычной задачей**, а не handler'ом: по условию
задания при повторном запуске `file` и `template` должны давать `ok`,
а задача перечитывания сервиса — снова `changed`.

Шаблоны:

- `templates/index.html.j2` — HTML-страница, в которой используются
  `{{ app_name }}`, `{{ nginx_port }}`, `{{ root_dir }}`.
- `templates/nginx-site.conf.j2` — конфиг Nginx с `listen {{ nginx_port }};`,
  `server_name {{ app_name }};`, `root {{ root_dir }};`.

Запуск и проверка:

    ansible-playbook site.yml --syntax-check
    ansible-playbook site.yml --check --diff
    ansible-playbook site.yml -K

Проверка через SSH-туннель:

    ssh -L 8080:localhost:8080 user@server

В браузере открыть `http://localhost:8080`.
Альтернативно на сервере:

    curl http://localhost:8080

Ожидаемый результат:

- HTML-страница открывается на порту 8080.
- В заголовке и на странице присутствует название сайта из `app_name`.

#### Смена параметров

Отредактируйте `vars` в `site.yml`, например:

```yaml
app_name: "newsite"
root_dir: "/var/www/newsite"
nginx_port: 9090
```

Запустите повторно:

    ansible-playbook site.yml -K

Проверьте через новый туннель:

    ssh -L 9090:localhost:9090 user@server

В браузере открыть `http://localhost:9090`.

Ожидаемый результат:

- Страница открывается на новом порту 9090.
- В HTML отображается новое название сайта.

#### Повторный запуск без изменения параметров

    ansible-playbook site.yml -K

Ожидаемый результат:

- `Ensure site directory exists` → `ok`.
- `Deploy HTML page` → `ok`.
- `Deploy Nginx site configuration` → `ok`.
- `Reload Nginx` → `changed`.

## Применение только к одному серверу

    ansible-playbook playbook.yml -K --limit web1
    ansible-playbook playbook.yml -K --limit staging
    ansible-playbook site.yml -K --limit web1

## Парольный sudo

Если `sudo` требует пароль, используйте флаг `-K`:

    ansible-playbook playbook.yml -K

Ansible запросит пароль sudo в интерактивном режиме.
Пароль не хранится в файлах репозитория и не передаётся через переменные.

## Проверка синтаксиса без запуска

Если под рукой нет Ubuntu-сервера, можно проверить корректность файлов:

    ansible-inventory -i inventory.ini --graph
    ansible-playbook --syntax-check playbook.yml
    ansible-playbook --syntax-check install-git.yml
    ansible-playbook --syntax-check remove-git.yml
    ansible-playbook --syntax-check site.yml

Все команды должны завершиться без ошибок.

## Ожидаемые итоговые выводы

### Первый запуск `playbook.yml`

    PLAY [Install and configure Nginx] *****************************************

    TASK [Gathering Facts] *****************************************************
    ok: [web1]
    ok: [web2]

    TASK [Install Nginx package] ***********************************************
    changed: [web1]
    changed: [web2]

    TASK [Ensure Nginx service is running and enabled] *************************
    changed: [web1]
    changed: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=3  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
    web2 : ok=3  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

### Повторный запуск `playbook.yml` (кэш apt действителен)

    TASK [Install Nginx package] ***********************************************
    ok: [web1]
    ok: [web2]

    TASK [Ensure Nginx service is running and enabled] *************************
    ok: [web1]
    ok: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
    web2 : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

### Запуск `install-git.yml`

    TASK [Install Git package] *************************************************
    changed: [web1]
    changed: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=2  changed=1  unreachable=0  failed=0
    web2 : ok=2  changed=1  unreachable=0  failed=0

### Запуск `remove-git.yml`

    TASK [Remove Git package] **************************************************
    changed: [web1]
    changed: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=2  changed=1  unreachable=0  failed=0
    web2 : ok=2  changed=1  unreachable=0  failed=0

### Повторный запуск `remove-git.yml`

    TASK [Remove Git package] **************************************************
    ok: [web1]
    ok: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=2  changed=0  unreachable=0  failed=0
    web2 : ok=2  changed=0  unreachable=0  failed=0

### Первый запуск `site.yml`

    PLAY [Configure Nginx site] ************************************************

    TASK [Gathering Facts] *****************************************************
    ok: [web1]
    ok: [web2]

    TASK [Ensure site directory exists] ***************************************
    changed: [web1]
    changed: [web2]

    TASK [Deploy HTML page] ***************************************************
    changed: [web1]
    changed: [web2]

    TASK [Deploy Nginx site configuration] ************************************
    changed: [web1]
    changed: [web2]

    TASK [Reload Nginx] *******************************************************
    changed: [web1]
    changed: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=5  changed=4  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
    web2 : ok=5  changed=4  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

### Повторный запуск `site.yml` без изменения параметров

    TASK [Ensure site directory exists] ***************************************
    ok: [web1]
    ok: [web2]

    TASK [Deploy HTML page] ***************************************************
    ok: [web1]
    ok: [web2]

    TASK [Deploy Nginx site configuration] ************************************
    ok: [web1]
    ok: [web2]

    TASK [Reload Nginx] *******************************************************
    changed: [web1]
    changed: [web2]

    PLAY RECAP *****************************************************************
    web1 : ok=5  changed=1  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
    web2 : ok=5  changed=1  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

## Чек-лист соответствия заданию

- [x] Пользователь SSH указан в `inventory.ini`, адреса серверов отсутствуют в плейбуках.
- [x] В `inventory.ini` есть `localhost` в `ungrouped`, группы `staging`, `production`,
      родительская группа `webservers`.
- [x] `playbook.yml` устанавливает и запускает Nginx, `systemctl is-active nginx` → `active`.
- [x] Повторный запуск `playbook.yml` до истечения кэша даёт `changed=0`.
- [x] `install-git.yml` устанавливает Git, `git --version` выводит версию.
- [x] `remove-git.yml` удаляет Git, `git --version` → `command not found`,
      Nginx продолжает работать.
- [x] Повторный запуск `remove-git.yml` завершается с `changed=0`.
- [x] При парольном sudo используется `-K`, пароль в файлах репозитория отсутствует.

### Дополнение: настраиваемый сайт

- [x] В репозитории лежат оба шаблона (`templates/index.html.j2`,
      `templates/nginx-site.conf.j2`) и плейбук `site.yml`.
- [x] Путь `src` в задачах `template` указывает на существующие файлы.
- [x] Каталог назначения `{{ root_dir }}` создаётся до записи страницы.
- [x] Название сайта берётся из переменной `app_name` и появляется в HTML.
- [x] После смены `nginx_port` страница открывается на новом порту.
- [x] При повторном запуске без изменения параметров задачи `file` и `template`
      дают `ok`, а задача перечитывания сервиса снова даёт `changed`.

## Примечание

Плейбуки написаны идемпотентно: повторный запуск при неизменном состоянии
сервера не вносит изменений (`changed=0`). Параметр `cache_valid_time: 3600`
позволяет не обновлять кэш apt повторно в течение часа, что дополнительно
снижает число изменений при повторных запусках. Исключение — задача
перечитывания Nginx в `site.yml`: по условию задания она должна каждый раз
давать `changed`, поэтому реализована обычной задачей, а не handler'ом.