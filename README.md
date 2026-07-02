# ansible-role-audit-server

> Rôle Ansible d'**audit complet en lecture seule** d'un serveur Linux.
> Génère un rapport Markdown structuré sur le contrôleur — **zéro fichier écrit sur la cible**.

---

## Comment ça fonctionne

```
Serveur cible                        Contrôleur Ansible
      │                                      │
      ├── command: lscpu ──────────────────>│
      ├── command: ss -tulpen ─────────────>│  register: variables
      ├── shell: sshd -T ──────────────────>│
      │            ...                       │
      │                                      ├── template: audit_report.md.j2
      │                                      └──> audit-reports/<hostname>-audit-<date>.md
      │
      └── (aucun fichier laissé sur la cible)
```

Toutes les tâches utilisent `changed_when: false`. Les seules écritures se font sur le **contrôleur** via `delegate_to: localhost`.

---

## Démarrage rapide

```bash
# Cloner le rôle dans le dossier de rôles Ansible
mkdir -p ~/.ansible/roles
git clone https://gitlab.com/babidi34/ansible-role-audit-server.git ~/.ansible/roles/ansible-role-audit-server
cd ~/.ansible/roles/ansible-role-audit-server

# Copier et adapter l'inventaire
cp inventory.example inventory

# Lancer l'audit
ansible-playbook audit.yml -i inventory

# Le rapport est dans :
# ./audit-reports/<hostname>-audit-<YYYY-MM-DD>.md
```

> Le playbook `audit.yml` référence le rôle par son nom `ansible-role-audit-server`.
> Si vous clonez le dépôt ailleurs, définissez `ANSIBLE_ROLES_PATH` vers le dossier parent du rôle.

### Options courantes

```bash
# Forcer la régénération si le rapport existe déjà
ansible-playbook audit.yml -i inventory -e "audit_force=true"

# Cibler un seul serveur
ansible-playbook audit.yml -i inventory -l mon-serveur

# Dossier de sortie personnalisé
ansible-playbook audit.yml -i inventory -e "audit_report_dir=/tmp/rapports"

# Désactiver la recherche SUID (lente sur grands systèmes)
ansible-playbook audit.yml -i inventory -e "audit_suid_search=false"
```

### Intégration dans un playbook existant

```yaml
- name: Audit de la flotte
  hosts: all
  become: true
  roles:
    - role: ansible-role-audit-server
      vars:
        audit_report_dir: "{{ playbook_dir }}/rapports"
        audit_force: true
        audit_suid_search: false        # désactiver si flotte importante
        audit_recent_packages_days: 7   # packages installés dans la semaine
```

---

## Contenu du rapport

| # | Section | Ce qui est collecté |
|:-:|---------|---------------------|
| 1 | **Informations générales** | hostname, FQDN, OS, kernel, architecture, virtualisation, timezone, uptime, synchronisation NTP (timedatectl / chrony / ntpq) |
| 2 | **Ressources système** | CPU (lscpu), load average, RAM, disques (df / lsblk), inodes, I/O, swap, options de montage (noexec / nosuid / nodev) |
| 3 | **Services & processus** | services actifs / en échec, services activés au boot, timers systemd, top 15 CPU & RAM, unit files custom (/etc/systemd/system/) |
| 4 | **Sécurité système** | config SSH (sshd -T), comptes utilisateurs, UID 0, shells actifs, sudoers, authorized\_keys, lastlog / last / lastb, fail2ban, auditd, AppArmor / SELinux, fichiers SUID/SGID, world-writable, capabilities, politique mots de passe (login.defs + PAM) |
| 5 | **Réseau & firewall** | interfaces, routes, ports + processus (ss -tulpen), connexions établies, règles firewall (ufw / nftables / iptables — auto-détecté), ip\_forward, résolveurs DNS (resolv.conf + resolvectl) |
| 6 | **Packages & mises à jour** | nombre de packages, mises à jour disponibles, mises à jour de sécurité, packages récemment installés, unattended-upgrades configuré ou non |
| 7 | **Kernel & sysctl** | paramètres de sécurité (randomize\_va\_space, dmesg\_restrict, syncookies…), modules chargés, erreurs dmesg |
| 8 | **Tâches planifiées** | crontab root, crontabs utilisateurs, /etc/cron.d, cron.daily / weekly / monthly |
| 9 | **Applications** | versions runtimes (python3, node, ruby, java, go), services web, config nginx complète, Docker (containers / images), certificats TLS avec dates d'expiration |
| 10 | **Base de données** | PostgreSQL (version, bases, rôles, connexions, pg\_hba.conf), MySQL / MariaDB |
| 11 | **Message broker** | RabbitMQ (queues, policies, vhosts, utilisateurs, plugins, config) |
| 12 | **Orchestration** | SaltStack (minion ID, statut, config, logs), Ansible |
| 13 | **Backups** | fichiers de backup détectés, Restic, Borg, crons de backup |
| 14 | **Monitoring & logs** | logrotate (fichiers configurés), agents de monitoring (node\_exporter, prometheus, grafana, zabbix…), erreurs journald, logs auth |
| 15 | **Résumé & alertes** | détection automatique des risques P0 / P1 / P2 |

### Alertes automatiques

| Niveau | Déclencheur |
|--------|-------------|
| **P0 Critique** | `PermitRootLogin yes`, authentification SSH par mot de passe, aucun firewall actif, compte avec UID 0 autre que root |
| **P1 Majeur** | Services systemd en échec, fail2ban inactif, mises à jour de sécurité disponibles, aucun backup détecté |
| **P2 Attention** | auditd absent, IP forwarding activé, aucun agent de monitoring, unattended-upgrades non configuré, /tmp sans noexec |

---

## Variables

### Rapport

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_report_dir` | `{{ playbook_dir }}/audit-reports` | Répertoire de sortie des rapports (sur le contrôleur) |
| `audit_force` | `false` | Régénère le rapport même s'il existe déjà pour la journée |

### Sections conditionnelles

Valeurs possibles : `true` (forcer), `false` (désactiver), `"auto"` (détection automatique).

| Variable | Défaut | Service concerné |
|----------|--------|-----------------|
| `audit_check_postgresql` | `"auto"` | PostgreSQL |
| `audit_check_mysql` | `"auto"` | MySQL / MariaDB |
| `audit_check_rabbitmq` | `"auto"` | RabbitMQ |
| `audit_check_saltstack` | `"auto"` | SaltStack |
| `audit_check_docker` | `"auto"` | Docker |
| `audit_check_nginx` | `"auto"` | Nginx |
| `audit_check_apache` | `"auto"` | Apache |

### Recherche de fichiers sensibles

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_suid_search` | `true` | Rechercher les fichiers SUID/SGID (peut être lent) |
| `audit_suid_paths` | `[/usr, /bin, /sbin, /usr/local/bin]` | Chemins de recherche pour SUID/SGID |
| `audit_world_writable_search` | `true` | Rechercher les fichiers world-writable |

### Divers

| Variable | Défaut | Description |
|----------|--------|-------------|
| `audit_log_lines` | `50` | Nombre de lignes de logs à inclure dans le rapport |
| `audit_recent_packages_days` | `30` | Fenêtre pour les packages récemment installés |

---

## Prérequis

- Ansible ≥ 2.12
- Accès SSH avec `become: true` (sudo)
- Aucune installation requise sur la cible

---

## Sécurité des rapports générés

Les rapports Markdown peuvent contenir des informations sensibles : adresses IP, comptes utilisateurs, clés SSH publiques autorisées, sudoers, extraits de configuration, journaux d'authentification, noms de bases de données, chemins de certificats et chemins de sauvegarde.

Par défaut :

- le dossier `audit-reports/` est créé sur le contrôleur avec le mode `0700` ;
- chaque rapport est créé avec le mode `0600` ;
- `audit-reports/` est ignoré par Git.

Ne publiez pas un rapport brut sans relecture et anonymisation.

### Distributions testées

| Distribution | Versions |
|-------------|---------|
| Debian | 11 (bullseye), 12 (bookworm), 13 (trixie) |
| Ubuntu | 20.04, 22.04, 24.04 |
| AlmaLinux / Rocky | 8, 9 |
| CentOS | 7, 8 |

---

## Structure du rôle

```
ansible-role-audit-server/
├── defaults/main.yml             # Variables par défaut
├── tasks/
│   ├── main.yml                  # Orchestration
│   ├── 01_system_info.yml        # Infos générales + NTP
│   ├── 02_resources.yml          # CPU, RAM, disques, swap, montages
│   ├── 03_services.yml           # Services systemd, processus, unit files custom
│   ├── 04_security.yml           # SSH, comptes, SUID, capabilities, politique mdp
│   ├── 05_network.yml            # Interfaces, ports, firewall, DNS
│   ├── 06_packages.yml           # Packages, mises à jour, unattended-upgrades
│   ├── 07_kernel.yml             # sysctl, modules, dmesg
│   ├── 08_crontabs.yml           # Crontabs
│   ├── 09_applications.yml       # Runtimes, web, Docker, TLS
│   ├── 10_database.yml           # PostgreSQL, MySQL
│   ├── 11_messaging.yml          # RabbitMQ
│   ├── 12_orchestration.yml      # SaltStack, Ansible
│   ├── 13_backups.yml            # Fichiers backup, Restic, Borg
│   ├── 14_logs.yml               # Logrotate, journald, auth.log, monitoring
│   └── 15_report.yml             # Génération du rapport Markdown
├── templates/audit_report.md.j2  # Template Jinja2
├── meta/main.yml
└── tests/
    ├── test.yml
    └── inventory_test
```

---

## Exemple de rapport généré (section résumé)

```markdown
## 15. Résumé & points d'attention

### Risques critiques (P0)
- **CRITIQUE** Root SSH autorisé (PermitRootLogin yes) — risque critique d'accès root direct
- **CRITIQUE** Aucun firewall actif — le serveur est exposé sans filtrage réseau

### Risques majeurs (P1)
- **MAJEUR** Services systemd en échec détectés — voir section 3
- **MAJEUR** fail2ban inactif ou absent — pas de protection contre le brute-force
- **MAJEUR** Mises à jour de sécurité disponibles — voir section 6

### Points d'attention (P2)
- auditd inactif ou absent — pas d'audit trail des appels système
- unattended-upgrades non configuré — mises à jour de sécurité automatiques absentes
- Aucun agent de monitoring détecté sur ce serveur
```

---

## Licence

MIT — voir le fichier [LICENSE](LICENSE).
