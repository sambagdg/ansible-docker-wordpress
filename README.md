# Déploiement automatisé d'une infrastructure Docker avec Ansible

![Ansible](https://img.shields.io/badge/Ansible-core%202.19-EE0000?logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-CE-2496ED?logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13%20trixie-A81D33?logo=debian&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-PHP%208.2-21759B?logo=wordpress&logoColor=white)

Projet réalisé dans le cadre du titre professionnel **Administrateur Système DevOps** (RNCP36061)
— Fiche 2 : *Automatiser le déploiement d'une infrastructure*.

À partir d'un cahier des charges client, ce projet automatise **sans intervention manuelle**
le déploiement d'une application WordPress conteneurisée sur deux serveurs :
un serveur applicatif et un serveur de base de données, pilotés depuis un nœud de contrôle Ansible.

---

## 1. Architecture

| Machine     | Rôle                              | IP (host-only)  | Ressources        |
|-------------|-----------------------------------|-----------------|-------------------|
| master-node | Nœud de contrôle Ansible          | 192.168.56.10   | 1 vCPU / 1 Go     |
| app-node    | Docker + conteneur WordPress      | 192.168.56.20   | 2 vCPU / 2 Go     |
| db-node     | Docker + conteneur MySQL 8.0      | 192.168.56.30   | 2 vCPU / 2 Go     |

```
                    ┌──────────────────────┐
                    │     master-node      │
                    │  Ansible (control)   │
                    │    192.168.56.10     │
                    └──────────┬───────────┘
                               │ SSH (clé ed25519)
              ┌────────────────┴────────────────┐
              ▼                                 ▼
   ┌──────────────────────┐         ┌──────────────────────┐
   │       app-node       │  3306   │       db-node        │
   │  Docker              │ ──────► │  Docker              │
   │  └─ wordpress_app:80 │         │  └─ mysql_db:3306    │
   │    192.168.56.20     │         │    192.168.56.30     │
   └──────────────────────┘         └──────────────────────┘
              ▲
              │ HTTP :80
         Navigateur
```

**Environnement :** VirtualBox 7.1 sur macOS Apple Silicon (M1) — VM Debian 13 ARM64.
Chaque VM dispose de deux cartes : **NAT** (accès Internet) et **host-only** `192.168.56.0/24`
(communication entre les VM et avec l'hôte).

## 2. Arborescence

```
.
├── inventory/
│   └── preprod/
│       ├── hosts.ini            # Inventaire pré-production (groupes app / db)
│       └── group_vars/
│           ├── all.yml          # Variables de déploiement (aucun secret)
│           └── vault.yml        # Secrets chiffrés (Ansible Vault, AES256)
├── playbook.yml                 # Playbook unique de déploiement
└── README.md
```

## 3. Prérequis

- 3 VM Debian 13 joignables sur le réseau `192.168.56.0/24`, avec accès Internet
- Sur **master-node** : Ansible et les collections
  ```bash
  sudo apt install -y ansible
  ansible-galaxy collection install community.docker ansible.mysql
  ```
- Authentification SSH par clé de master-node vers app-node et db-node
  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/id_ansible -N ""
  ssh-copy-id -i ~/.ssh/id_ansible.pub samba@192.168.56.20
  ssh-copy-id -i ~/.ssh/id_ansible.pub samba@192.168.56.30
  ```
- `sudo` sans mot de passe pour l'utilisateur de déploiement sur les nœuds gérés
- Horloge des VM synchronisée (`timedatectl set-ntp true`)

## 4. Procédure de déploiement

```bash
# 1. Vérifier la connectivité Ansible
ansible all -i inventory/preprod/hosts.ini -m ping

# 2. Vérifier la syntaxe du playbook
ansible-playbook -i inventory/preprod/hosts.ini playbook.yml --syntax-check --ask-vault-pass

# 3. Déployer en pré-production
ansible-playbook -i inventory/preprod/hosts.ini playbook.yml --ask-vault-pass
```

### Ce que fait le playbook

Un **playbook unique** est exécuté sur le groupe `docker_hosts` (app-node + db-node).
Les conditions `when: "'db' in group_names"` / `when: "'app' in group_names"` garantissent
que chaque serveur n'exécute que les tâches qui le concernent.

| Étape | Tâches                                                                 | Cible     |
|-------|------------------------------------------------------------------------|-----------|
| 1     | Prérequis APT, dépôt officiel Docker (arch. détectée), Docker CE, SDK Python | les deux |
| 2     | Démarrage + activation du service Docker, ajout de l'utilisateur au groupe `docker` | les deux |
| 3     | Volume `mysql_data`, conteneur MySQL, base `wordpress`, utilisateur `wp_user` | db-node |
| 4     | Conteneur WordPress relié à MySQL, installation automatique du site via wp-cli | app-node |
| 5     | Vérification de l'état des conteneurs                                   | les deux |

Le déploiement est **idempotent** : une seconde exécution renvoie `changed=0` sur les deux hôtes.

## 5. Variables

### `group_vars/all.yml` — paramètres non sensibles

| Variable                   | Valeur                        | Rôle                                  |
|----------------------------|-------------------------------|---------------------------------------|
| `docker_packages`          | apt-transport-https, ca-certificates, curl, gnupg, lsb-release | Prérequis Docker |
| `mysql_container_name`     | `mysql_db`                    | Nom du conteneur base de données      |
| `mysql_image`              | `mysql:8.0`                   | Image MySQL                           |
| `mysql_host_port` / `mysql_container_port` | `3306` / `3306` | Port publié / port interne         |
| `mysql_database`           | `wordpress`                   | Base applicative                      |
| `mysql_user`               | `wp_user`                     | Utilisateur applicatif                |
| `wordpress_container_name` | `wordpress_app`               | Nom du conteneur applicatif           |
| `wordpress_image`          | `wordpress:php8.2-apache`     | Image WordPress                       |
| `wordpress_host_port` / `wordpress_container_port` | `80` / `80` | Port publié / port interne       |
| `wp_site_title`, `wp_admin_user`, `wp_admin_email`, `wp_site_url` | — | Paramètres d'installation du site |

### `group_vars/vault.yml` — secrets chiffrés (Ansible Vault)

| Variable                    | Rôle                               |
|-----------------------------|------------------------------------|
| `vault_mysql_root_password` | Mot de passe root MySQL            |
| `vault_mysql_user_password` | Mot de passe de `wp_user`          |
| `vault_wp_admin_password`   | Mot de passe administrateur WordPress |

```bash
ansible-vault create inventory/preprod/group_vars/vault.yml   # création
ansible-vault edit   inventory/preprod/group_vars/vault.yml   # modification
```

> Le fichier `vault.yml` est versionné **chiffré** ; le mot de passe Vault n'est jamais stocké dans le dépôt.

## 6. Tests de validation

| Test                         | Commande                                                                 | Résultat attendu |
|------------------------------|--------------------------------------------------------------------------|------------------|
| Service Docker actif         | `ansible docker_hosts -i inventory/preprod/hosts.ini -b -m command -a "systemctl is-active docker"` | `active` |
| Conteneurs présents          | `ansible docker_hosts -i inventory/preprod/hosts.ini -b -m command -a "docker ps"` | `wordpress_app` / `mysql_db` Up |
| Base de données démarrée     | `ansible db -i inventory/preprod/hosts.ini -b -m shell -a "docker exec mysql_db sh -c 'mysqladmin ping -uroot -p\"\$MYSQL_ROOT_PASSWORD\"'"` | `mysqld is alive` |
| Accès HTTP                   | `curl -I http://192.168.56.20`                                           | `HTTP/1.1 200 OK` |
| Accès navigateur             | `http://192.168.56.20` puis `/wp-admin`                                  | Site + tableau de bord |
| Idempotence                  | Seconde exécution du playbook                                           | `changed=0` |

## 7. Adaptations par rapport au cahier des charges initial

Le sujet prévoyait des VM Ubuntu x86. Le projet a été adapté à **Debian 13 sur ARM64** :

- dépôt Docker `linux/debian` au lieu de `linux/ubuntu` ;
- architecture du dépôt calculée à partir des facts :
  `arch={{ 'arm64' if ansible_architecture == 'aarch64' else 'amd64' }}` ;
- SDK Python installés par APT (`python3-docker`, `python3-pymysql`) plutôt que `pip`
  (Debian 13 applique la PEP 668) ;
- modules MySQL migrés de `community.mysql` vers `ansible.mysql` (dépréciation annoncée).

## 8. Difficultés rencontrées et résolutions

| Incident | Diagnostic | Correction |
|----------|-----------|------------|
| Échec de `apt update` (« Failed to update apt cache ») | Signatures OpenPGP des dépôts « Not live until… » : horloge des VM clonées en retard | `timedatectl set-ntp true` sur toutes les VM |
| Avertissements de dépréciation des modules MySQL | Lecture de la documentation : migration vers la collection `ansible.mysql` | Installation de `ansible.mysql`, mise à jour des noms de modules |
| Site inaccessible après modification (panne simulée) | `docker ps` → `80->8080`, alors qu'Apache écoute sur `80` | `wordpress_container_port: 80` dans `all.yml`, réexécution du playbook |

## Auteur

**Samba Gandega** — Administrateur Système & DevOps | Développeur Full-Stack Java/Angular
🌐 [sambagandega.com](https://sambagandega.com)

## Aperçu

| Inventaire | Déploiement |
|---|---|
| ![Inventaire](docs/screenshots/inventaire-graph.png) | ![Déploiement](docs/screenshots/deploiement-recap.png) |

| Idempotence (`changed=0`) | Conteneurs |
|---|---|
| ![Idempotence](docs/screenshots/idempotence.png) | ![docker ps](docs/screenshots/docker-ps.png) |

![WordPress déployé](docs/screenshots/wordpress.png)
