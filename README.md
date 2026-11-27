# Ansible I: Two-Tier Web Platform Automation

Automated deployment and configuration management of a two-tier web platform (Nginx + Redis) on Ubuntu 22.04 using Ansible.

## Project Highlights
- **Project & Inventory:** Custom `ansible.cfg` and structured YAML inventory (`lab`, `web`, `db`) with `group_vars` and `host_vars`.
- **Idempotent Bootstrapping:** Python installation on bare nodes via `raw` module with `changed_when` guards.
- **Security & Baseline Role (`common`):** Automated package installation, `devops` admin group/users, `visudo`-validated sudoers drop-in, and dynamic Jinja2 MOTD.
- **Web Tier Role (`webserver`):** Nginx deployment using Jinja2 templates (`site.conf.j2`, `index.html.j2`) and chained handlers (`nginx -t` validation before reload).
- **Cache Tier & Vault (`redis`):** Password-protected Redis server with AES256-encrypted secrets via Ansible Vault and `no_log: true`.
- **Orchestration (`site.yml`):** Tag-based execution, drift detection (`--check --diff`), and zero-downtime rolling updates (`serial: 1`).
