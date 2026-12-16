# <img src="images/logo-sio.png" alt="Logo SIO" height="45" align="right"> TP – Bilan intermédiaire

| Mathis PAHU | SISR | SIO2 |
| --- | --- | --- |

---

## 📋 Sommaire

1. [Configurations de la VM](#i---configurations-de-la-vm)
2. [Script install_docker.sh](#ii---script-install_dockersh)
3. [WordPress + Zabbix avec Docker Compose](#iii---wordpress--zabbix-avec-docker-compose)
4. [Vérification](#iv---vérification)
5. [GitHub](#v---github)

---

## I - Configurations de la VM

Nous utilisons une VM Debian 12 → 192.168.20.185

| Commande | Fonction |
| --- | --- |
| `ip a` | Afficher l'adresse IP |
| `apt update` | Mettre à jour la liste des paquets |
| `apt install -y curl nano` | Installer curl et nano |

![Adresse IP de la VM](images/01-ip-a.png)
Adresse IP de la VM

![Mise à jour + installation de curl et nano](images/02-apt.png)
Mise à jour + installation de curl et nano

---

## II - Script install_docker.sh

Nous installons la dernière version de Docker + Docker Compose via le script officiel.

| Commande | Fonction |
| --- | --- |
| `nano install_docker.sh` | Créer le script |
| `curl -fsSL https://get.docker.com \| sh` | Installer Docker + Compose |
| `chmod +x install_docker.sh` | Rendre le script exécutable |
| `./install_docker.sh` | Lancer le script |
| `docker compose version` | Vérifier la version |

![Contenu du script](images/03-script.png)
Contenu du script

![Création et lancement du script](images/04-lancement-script.png)
Création et lancement du script

![Docker Compose installé](images/05-compose-version.png)
Docker Compose installé

---

## III - WordPress + Zabbix avec Docker Compose

| Commande | Fonction |
| --- | --- |
| `nano docker-compose.yml` | Écrire le fichier Compose |
| `sudo docker compose up -d` | Lancer les conteneurs |
| `sudo docker compose ps` | Voir l'état des conteneurs |

`nano docker-compose.yml`

```yaml
services:
  wp-db:
    image: mariadb:11
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: wp
      MARIADB_ROOT_PASSWORD: root
  wordpress:
    image: wordpress
    ports: ["8080:80"]
    environment:
      WORDPRESS_DB_HOST: wp-db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: wp
  zbx-db:
    image: mysql:8.0
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_bin --log_bin_trust_function_creators=1
    environment:
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix
      MYSQL_ROOT_PASSWORD: root
  zabbix-server:
    image: zabbix/zabbix-server-mysql:alpine-7.0-latest
    environment:
      DB_SERVER_HOST: zbx-db
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix
      MYSQL_ROOT_PASSWORD: root
  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:alpine-7.0-latest
    ports: ["8081:8080"]
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: zbx-db
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix
      PHP_TZ: Europe/Paris
```

![Lancement et état des conteneurs](images/06-compose-up.png)
Lancement et état des conteneurs

| Service | Image | Port |
| --- | --- | --- |
| wordpress | wordpress | 8080 → 80 |
| wp-db | mariadb:11 | interne |
| zabbix-server | zabbix-server-mysql:7.0 | interne (10051) |
| zabbix-web | zabbix-web-nginx-mysql:7.0 | 8081 → 8080 |
| zbx-db | mysql:8.0 | interne |

---

## IV - Vérification

| Commande | Fonction |
| --- | --- |
| `sudo docker compose logs -f` | Voir les journaux |
| `sudo docker compose stop` | Arrêter les conteneurs |
| `sudo docker compose start` | Relancer les conteneurs |
| `sudo docker compose down` | Supprimer les conteneurs |

| Application | URL | Identifiants |
| --- | --- | --- |
| WordPress | http://192.168.20.185:8080 | créés à l'installation |
| Zabbix | http://192.168.20.185:8081 | Admin / zabbix |

![WordPress accessible sur le port 8080](images/07-wordpress.png)
WordPress accessible sur le port 8080

![Zabbix accessible sur le port 8081](images/08-zabbix-login.png)
Zabbix accessible sur le port 8081

![Tableau de bord Zabbix](images/09-zabbix-dashboard.png)
Tableau de bord Zabbix

---

## V - GitHub

| Commande | Fonction |
| --- | --- |
| `git init` | Créer le dépôt local |
| `git add .` | Ajouter les fichiers |
| `git commit -m "..."` | Enregistrer les changements |
| `git remote add origin` | Lier au dépôt GitHub |
| `git push -u origin main` | Envoyer sur GitHub |
| `git clone` | Récupérer le projet |

| Fichier | Rôle |
| --- | --- |
| `install_docker.sh` | Installation de Docker + Compose |
| `docker-compose.yml` | WordPress + Zabbix |

```bash
git init && git add . && git commit -m "tp-bilan-SISR"
git remote add origin https://github.com/MathisPahu/tp-bilan-sisr.git
git push -u origin main
```

Nous redéployons le projet sur une VM vierge :

```bash
git clone https://github.com/MathisPahu/tp-bilan-sisr.git && cd tp-bilan-sisr
./install_docker.sh && sudo docker compose up -d
```
