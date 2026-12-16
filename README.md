# TP Bilan Intermédiaire SISR – Docker, WordPress & Zabbix

## Objectif
Déployer WordPress et Zabbix avec Docker sur une VM Debian minimale hébergée sur Proxmox.

## Environnement
| Élément | Valeur |
|---|---|
| Hyperviseur | Proxmox VE |
| OS de la VM | Debian 12 (sans interface graphique) |
| Ressources | 2 vCPU, 4 Go RAM, 32 Go disque |

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `install_docker.sh` | Installe la dernière version de Docker et Docker Compose (script officiel Docker) |
| `docker-compose.yml` | Déploie WordPress + MariaDB et Zabbix + MySQL |
| `README.md` | Documentation du projet |

## Installation

### 1. Prérequis
```bash
sudo apt update && sudo apt install -y git curl
```

### 2. Récupérer le projet
```bash
git clone https://github.com/MathisPahu/tp-bilan-sisr.git
cd tp-bilan-sisr
```

### 3. Installer Docker
```bash
chmod +x install_docker.sh
./install_docker.sh
```
Ensuite, **se déconnecter puis se reconnecter** (ou taper `newgrp docker`) pour utiliser Docker sans `sudo`.

Vérification :
```bash
docker --version
docker compose version
```

### 4. Lancer WordPress et Zabbix
```bash
docker compose up -d
docker compose ps
```
Les 5 conteneurs doivent être à l'état `Up`.

## Accès aux services (mapping de ports)
| Service | Port VM → conteneur | URL | Identifiants |
|---|---|---|---|
| WordPress | 8080 → 80 | http://IP_VM:8080 | créés lors de l'installation |
| Zabbix | 8081 → 8080 | http://IP_VM:8081 | Admin / zabbix |

L'IP de la VM s'obtient avec `ip a`.

## Exploitation
| Action | Commande |
|---|---|
| État des conteneurs | `docker compose ps` |
| Voir les logs | `docker compose logs -f` |
| Arrêter | `docker compose down` |
| Redémarrer | `docker compose restart` |
| Mettre à jour le projet | `git pull && docker compose up -d` |
| Mettre à jour les images | `docker compose pull && docker compose up -d` |

## Dépannage
| Problème | Solution |
|---|---|
| `permission denied ... docker.sock` | `sudo usermod -aG docker $USER` puis se reconnecter |
| Zabbix affiche une erreur au 1er lancement | Attendre 1 à 2 minutes (création de la base) |
| Port déjà utilisé | Modifier le port de gauche dans `docker-compose.yml` |

> Note : Docker Compose est installé en plugin, la commande est `docker compose` (avec un espace).

## Auteur
Mathis Pahu – BTS SIO SISR – 2026
