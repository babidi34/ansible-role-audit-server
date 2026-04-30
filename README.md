# ansible-role-audit-server

Rôle Ansible d'**audit complet d'un serveur Linux**.

**Principe fondamental** : lecture seule, zéro fichier écrit sur la cible. Toutes les commandes sont exécutées via des tasks Ansible (`command`/`shell`), les résultats stockés en variables, et le rapport Markdown généré sur le contrôleur via template Jinja2.

---

## Fonctionnement

```
Serveur cible              Contrôleur Ansible
      │                          │
      ├── command: lscpu ────────>│ register: cpu_info
      ├── command: ss -tulpen ───>│ register: ports_info
      ├── command: sshd -T ──────>│ register: sshd_config
      │         ...               │
      │                          ├── template: audit_report.md.j2
      │                          └──> audit-reports/<hostname>-audit-<date>.md
      │
      └── (aucun fichier laissé sur la cible)
```

---

## Contenu du rapport

| # | Section | Informations collectées |
|---|---------|------------------------|
| 1 | **Informations générales** | hostname, FQDN, OS, kernel, architecture, virtualisation, timezone, uptime |
| 2 | **Ressources système** | CPU (lscpu), load average, RAM (free), disques (df/lsblk), inodes, I/O |
| 3 | **Services & processus** | services actifs/en échec, services activés au boot, timers systemd, top 15 CPU/RAM |
| 4 | **Sécurité système** | config SSH complète (sshd -T), comptes UID≥1000, comptes UID=0, shells actifs, sudoers, authorized_keys, lastlog, last, lastb, fail2ban, auditd, AppArmor/SELinux, fichiers SUID/SGID, world-writable, capabilities |
| 5 | **Réseau & firewall** | interfaces, routes, ports + processus (ss), connexions établies, règles firewall (ufw/nftables/iptables auto-détecté), ip_forward |
| 6 | **Packages & mises à jour** | nb packages installés, mises à jour disponibles, mises à jour de sécurité, packages récents (N jours) |
| 7 | **Kernel & sysctl** | paramètres sécurité (`randomize_va_space`, `dmesg_restrict`, redirects, syncookies…), modules chargés, erreurs dmesg |
| 8 | **Tâches planifiées** | crontab root, crontabs utilisateurs, /etc/cron.d, cron.daily/weekly/monthly, /etc/crontab |
| 9 | **Applications** | services web détectés, nginx (config), Docker (containers/images), certificats TLS (dates d'expiration) |
| 10 | **Base de données** | PostgreSQL (version, bases, rôles, connexions, pg_hba.conf), MySQL/MariaDB |
| 11 | **Message broker** | RabbitMQ (queues, policies, vhosts, utilisateurs, plugins, config) |
| 12 | **Orchestration** | SaltStack (minion ID, statut, config, logs), Ansible |
| 13 | **Backups** | fichiers de backup détectés, Restic, Borg, crons de backup |
| 14 | **Monitoring & logs** | agents de monitoring (node_exporter, prometheus, grafana…), erreurs journald, erreurs critiques, logs auth |
| 15 | **Résumé & points d'attention** | détection automatique des risques P0/P1/P2 |

### Détection automatique des risques

Le rapport génère automatiquement une section de synthèse avec les anomalies détectées :

| Niveau | Exemples de détections |
|--------|----------------------|
| **P0 — Critique** | Root SSH autorisé, authentification par mot de passe SSH, absence de firewall, comptes UID 0 non-root |
| **P1 — Majeur** | Services systemd en échec, fail2ban inactif, mises à jour de sécurité disponibles, absence de backups |
| **P2 — Attention** | IP forwarding activé, auditd absent, absence d'agent de monitoring |

---

## Prérequis

- Ansible ≥ 2.12
- Accès SSH à la cible avec `become` (sudo)
- Aucun prérequis sur la cible (pas d'installation nécessaire)

### Distributions supportées

| Distribution | Versions |
|-------------|---------|
| Debian | bullseye (11), bookworm (12), trixie (13) |
| Ubuntu | focal (20.04), jammy (22.04), noble (24.04) |
| AlmaLinux / Rocky | 8, 9 |
| CentOS | 7, 8 |

---

## Démarrage rapide

```bash
# 1. Installer le rôle
ansible-galaxy install babidi34.audit_server

# 2. Copier les fichiers de démarrage
cp inventory.example inventory   # puis éditer avec vos IPs

# 3. Lancer l'audit
ansible-playbook audit.yml -i inventory

# 4. Le rapport est dans ./audit-reports/<hostname>-audit-<date>.md
```

> Le repo inclut un [`audit.yml`](audit.yml) et un [`inventory.example`](inventory.example) prêts à l'emploi.

### Analyser le rapport généré

Utilisez le skill [`analyze-audit-report`](https://gitlab.com/babidi34/skill-forge/-/blob/main/skills/analyze-audit-report.md) dans [skill-forge](https://gitlab.com/babidi34/skill-forge) pour obtenir automatiquement une analyse priorisée des risques avec un plan d'action :

```bash
# Dans Claude Code, depuis le dossier contenant le rapport :
/analyze-audit-report
```

---

## Installation

### Via ansible-galaxy

```bash
ansible-galaxy install babidi34.audit_server
```

### Manuellement

```bash
git clone https://gitlab.com/babidi34/ansible-role-audit-server.git \
  ~/.ansible/roles/ansible-role-audit-server
```

---

## Utilisation

### Playbook minimal

```yaml
- name: Audit serveur
  hosts: all
  become: true
  roles:
    - role: ansible-role-audit-server
```

```bash
ansible-playbook audit.yml -i inventory
```

### Avec options

```bash
# Forcer la régénération du rapport même s'il existe déjà
ansible-playbook audit.yml -i inventory -e "audit_force=true"

# Cibler un serveur spécifique
ansible-playbook audit.yml -i inventory -l mon-serveur

# Changer le dossier de sortie des rapports
ansible-playbook audit.yml -i inventory -e "audit_report_dir=/tmp/rapports"
```

---

## Variables

### Rapport

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_report_dir` | `{{ playbook_dir }}/audit-reports` | Répertoire de sortie des rapports sur le contrôleur |
| `audit_force` | `false` | Régénère le rapport même s'il existe déjà |

### Sections conditionnelles

Ces sections sont activées automatiquement si le service/outil est détecté (`"auto"`), mais peuvent être forcées ou désactivées.

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_check_postgresql` | `"auto"` | Audit PostgreSQL (`true` / `false` / `"auto"`) |
| `audit_check_mysql` | `"auto"` | Audit MySQL/MariaDB |
| `audit_check_rabbitmq` | `"auto"` | Audit RabbitMQ |
| `audit_check_saltstack` | `"auto"` | Audit SaltStack |
| `audit_check_docker` | `"auto"` | Audit Docker |
| `audit_check_nginx` | `"auto"` | Audit Nginx |

### Recherche de fichiers sensibles

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_suid_search` | `true` | Rechercher les fichiers SUID/SGID |
| `audit_suid_paths` | `[/usr, /bin, /sbin, /usr/local/bin]` | Chemins de recherche SUID |
| `audit_world_writable_search` | `true` | Rechercher les fichiers world-writable |

### Divers

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_log_lines` | `50` | Nombre de lignes de logs à inclure |
| `audit_recent_packages_days` | `30` | Fenêtre de temps pour les packages récents |

---

## Structure du rapport généré

Le rapport est généré au format Markdown dans :

```
audit-reports/<hostname>-audit-<YYYY-MM-DD>.md
```

Exemple de structure :

```markdown
# Rapport d'audit serveur — mon-serveur

## 1. Informations générales
## 2. Ressources système
## 3. Services & processus
## 4. Sécurité système
## 5. Réseau & firewall
## 6. Packages & mises à jour
## 7. Kernel & paramètres sécurité
## 8. Tâches planifiées
## 9. Applications
## 10. Base de données
## 11. Message broker
## 12. Orchestration
## 13. Backups
## 14. Monitoring & logs
## 15. Résumé & points d'attention  ← détection automatique des risques
```

---

## Structure du rôle

```
ansible-role-audit-server/
├── defaults/
│   └── main.yml              # Variables par défaut
├── tasks/
│   ├── main.yml              # Orchestration
│   ├── 01_system_info.yml    # Infos générales
│   ├── 02_resources.yml      # CPU, RAM, disques
│   ├── 03_services.yml       # Services systemd, processus
│   ├── 04_security.yml       # SSH, comptes, SUID, capabilities...
│   ├── 05_network.yml        # Interfaces, ports, firewall
│   ├── 06_packages.yml       # Packages, mises à jour
│   ├── 07_kernel.yml         # sysctl, modules, dmesg
│   ├── 08_crontabs.yml       # Crontabs, timers
│   ├── 09_applications.yml   # Web, Docker, TLS
│   ├── 10_database.yml       # PostgreSQL, MySQL
│   ├── 11_messaging.yml      # RabbitMQ
│   ├── 12_orchestration.yml  # SaltStack, Ansible
│   ├── 13_backups.yml        # Fichiers backup, Restic, Borg
│   ├── 14_logs.yml           # journald, auth.log, monitoring
│   └── 15_report.yml         # Génération du rapport .md
├── templates/
│   └── audit_report.md.j2    # Template Jinja2 du rapport
├── vars/
│   └── main.yml              # Variables internes (commandes par OS)
├── meta/
│   └── main.yml
└── tests/
    ├── test.yml
    └── inventory_test        # Inventaire d'exemple (Vagrant)
```

---

## Exemple de sortie (section résumé)

```markdown
## 15. Résumé & points d'attention

### Risques critiques (P0)
- **CRITIQUE** **Root SSH autorisé** (`PermitRootLogin yes`) — risque critique d'accès root direct
- **CRITIQUE** **Aucun firewall actif** — le serveur est exposé sans filtrage réseau

### Risques majeurs (P1)
- **MAJEUR** **Services systemd en échec détectés** — voir section 3
- **MAJEUR** **fail2ban inactif ou absent** — pas de protection contre le brute-force
- **MAJEUR** **Mises à jour de sécurité disponibles** — voir section 6

### Points d'attention (P2)
- auditd inactif ou absent — pas d'audit trail des appels système
- Aucun agent de monitoring détecté sur ce serveur
```

---

## Licence

MIT
