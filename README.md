# FlaskSible – Ansible Automation Project

**FlaskSible** is a modular Ansible automation project that provisions, configures, and deploys a 3-tier Python web stack (**Nginx + Flask/Gunicorn + Redis**) across Ubuntu/Debian servers in a single playbook execution.

Once deployed, opening the web server's IP address in a browser displays a custom welcome page with a **live visitor counter backed by Redis** that increments on every page refresh.

---

## Architecture & Roles

| Role | Responsibility |
| :--- | :--- |
| `common` | Updates apt cache, installs core utilities (`curl`, `git`, `python3`, `python3-pip`, `python3-venv`, `acl`), creates the dedicated non-root `flaskapp` user/group, and configures `.ssh` directory permissions. |
| `database` | Installs `redis-server`, deploys a hardened Jinja2 `redis.conf.j2` (bind IP, port `6379`, `requirepass` authentication), and triggers a handler to restart Redis on configuration changes. |
| `webserver` | Installs `nginx`, sets up an isolated Python virtualenv (`flask`, `redis`, `gunicorn`) in `/var/www/flask-app`, deploys `app.py.j2`, configures a persistent systemd unit (`flaskapp.service.j2`), and configures Nginx (`nginx.conf.j2`) to reverse-proxy port `80` to Gunicorn with reload/restart handlers. |

---

## Project Structure

```text
FlaskSible/
├── ansible.cfg
├── inventory/
│   └── hosts
├── group_vars/
│   └── all.yml
├── playbook.yml
└── roles/
    ├── common/
    │   └── tasks/main.yml
    ├── database/
    │   ├── tasks/main.yml
    │   ├── templates/redis.conf.j2
    │   └── handlers/main.yml
    └── webserver/
        ├── tasks/main.yml
        ├── templates/
        │   ├── app.py.j2
        │   ├── flaskapp.service.j2
        │   └── nginx.conf.j2
        └── handlers/main.yml
```

---

## Requirements

- **Control Node:** Ansible 2.9+ on Linux or WSL2 Ubuntu with SSH access to managed nodes.
- **Managed Nodes:** 1 or 2 Ubuntu/Debian servers (tested on Ubuntu 24.04 LTS) with Python 3 installed.

---

## Quick Start

1. **Configure Target Hosts:**
   Update the IP addresses in `inventory/hosts` under `[database]` and `[webserver]`.

2. **Customize Variables (Optional):**
   Review `group_vars/all.yml` and set your own `redis_password`, `app_title`, `app_message`, ports, and paths (no values are hardcoded in tasks or templates).

3. **Verify Syntax & Connectivity:**
   ```bash
   ansible-playbook --syntax-check playbook.yml
   ansible all -m ping
   ```

4. **Run the Playbook:**
   ```bash
   ansible-playbook playbook.yml
   ```

5. **Idempotency Check:**
   Run the playbook a second consecutive time and confirm `changed=0` and `failed=0`:
   ```bash
   ansible-playbook playbook.yml
   ```

6. **Verify Live Application:**
   - Open `http://<webserver-ip>/` in your browser and refresh to watch the Redis visitor counter increment.
   - Health endpoint: `http://<webserver-ip>/health`

---

## Live Verification Screenshots

### Ansible Idempotency Check (`changed=0`, `failed=0`)
![Ansible Playbook Idempotency Check](screenshots/idempotency-check.png)

### Before Refresh (Visitor Counter = 8)
![Live Redis Visitor Counter - Before Refresh](screenshots/visitor-counter-before-refresh.jpg)

### After Refresh (Visitor Counter = 9)
![Live Redis Visitor Counter - After Refresh](screenshots/visitor-counter-after-refresh.jpg)
