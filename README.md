# TP Bilan intermédiaire – SISR

**Mathis PAHU** – SIO2 SISR

Déploiement de **WordPress** et **Zabbix** avec Docker Compose sur une VM Debian 12 (Proxmox).

---

## Sommaire

1. [VM Debian 12 sur Proxmox](#1---vm-debian-12-sur-proxmox)
2. [Script install_docker.sh](#2---script-install_dockersh)
3. [WordPress + Zabbix avec Docker Compose](#3---wordpress--zabbix-avec-docker-compose)
4. [Vérification](#4---vérification)
5. [Exploitation](#5---exploitation)

---

## 1 - VM Debian 12 sur Proxmox

VM minimaliste Debian 12, IP **192.168.20.185**.

```bash
ip a
sudo apt update && sudo apt install -y curl nano git
```

---

## 2 - Script `install_docker.sh`

Installe la dernière version de Docker + Docker Compose via le script officiel.

```bash
curl -fsSL https://get.docker.com | sh
```

---

## 3 - WordPress + Zabbix avec Docker Compose

| Service | Image | Port |
| --- | --- | --- |
| wordpress | wordpress | 8080 → 80 |
| wp-db | mariadb:11 | interne |
| zabbix-server | zabbix-server-mysql:7.0 | interne (10051) |
| zabbix-web | zabbix-web-nginx-mysql:7.0 | 8081 → 8080 |
| zbx-db | mysql:8.0 | interne |

---

## Installation rapide

```bash
git clone https://github.com/MathisPahu/tp-bilan-sisr.git && cd tp-bilan-sisr
chmod +x install_docker.sh && ./install_docker.sh
sudo docker compose up -d
sudo docker compose ps
```

---

## 4 - Vérification

| Application | URL | Identifiants |
| --- | --- | --- |
| WordPress | http://IP_VM:8080 | créés à l'installation |
| Zabbix | http://IP_VM:8081 | Admin / zabbix |

---

## 5 - Exploitation

| Commande | Rôle |
| --- | --- |
| `sudo docker compose ps` | État des conteneurs |
| `sudo docker compose logs -f` | Journaux en direct |
| `sudo docker compose stop` / `start` | Arrêter / relancer |
| `sudo docker compose down` | Supprimer les conteneurs (volumes conservés) |

---

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `install_docker.sh` | Installation de Docker + Compose |
| `docker-compose.yml` | WordPress + Zabbix |
| `README.md` | Utilisation et exploitation |
