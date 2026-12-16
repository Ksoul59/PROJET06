# PROJET06.4 — Construire Nextcloud avec Docker Compose

Tu vas créer le `.env` et toute la stack Compose directement dans la VM. Ne
téléverse pas de fichiers prêts à l'emploi depuis l'hôte.

## 1. Préparer la VM

Sur l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.4-nextcloud
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-nextcloud
```

Dans la VM :

```bash
sudo docker --version
sudo docker compose version
mkdir -p ~/nextcloud-compose
cd ~/nextcloud-compose
```

## 2. Créer le `.env`

Crée le fichier dans la VM :

```bash
nano .env
```

Ajoute les variables nécessaires et remplace les trois secrets par des
valeurs uniques. Tu peux en générer une avec `openssl rand -base64 32`.

```dotenv
COMPOSE_PROJECT_NAME=nextcloud-compose
NEXTCLOUD_IMAGE=nextcloud:32-apache
MARIADB_IMAGE=mariadb:11.4
REDIS_IMAGE=redis:7.4-alpine
NEXTCLOUD_BIND_ADDRESS=127.0.0.1
NEXTCLOUD_HTTP_PORT=8083
NEXTCLOUD_TRUSTED_DOMAINS=127.0.0.1 localhost
NEXTCLOUD_ADMIN_USER=nc-admin
NEXTCLOUD_ADMIN_PASSWORD=REMPLACE_PAR_UN_SECRET_ADMIN
MARIADB_DATABASE=nextcloud
MARIADB_USER=nextcloud
MARIADB_PASSWORD=REMPLACE_PAR_UN_SECRET_BDD
MARIADB_ROOT_PASSWORD=REMPLACE_PAR_UN_SECRET_ROOT
TZ=Europe/Paris
```

Protège les secrets :

```bash
chmod 600 .env
```

## 3. Construire `compose.yaml`

Crée le YAML directement dans la VM :

```bash
nano compose.yaml
```

Nano ouvre un fichier vide. Saisis le Compose complet du bloc ci-dessous en une
seule fois : il contient les quatre services, le réseau et les volumes.
Enregistre avec `Ctrl+O`, confirme avec `Entrée`, puis quitte avec `Ctrl+X`.

### Fichier Compose complet

Compose ce YAML dans `compose.yaml` directement dans la VM :

```yaml
---
services:
  db:
    image: "${MARIADB_IMAGE:?Set MARIADB_IMAGE in .env}"
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: "${MARIADB_DATABASE:?Set MARIADB_DATABASE in .env}"
      MARIADB_USER: "${MARIADB_USER:?Set MARIADB_USER in .env}"
      MARIADB_PASSWORD: "${MARIADB_PASSWORD:?Set MARIADB_PASSWORD in .env}"
      MARIADB_ROOT_PASSWORD: "${MARIADB_ROOT_PASSWORD:?Set MARIADB_ROOT_PASSWORD in .env}"
      TZ: "${TZ:-Europe/Paris}"
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - nextcloud_net
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  redis:
    image: "${REDIS_IMAGE:?Set REDIS_IMAGE in .env}"
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    networks:
      - nextcloud_net
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 12

  app:
    image: "${NEXTCLOUD_IMAGE:?Set NEXTCLOUD_IMAGE in .env}"
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "${NEXTCLOUD_BIND_ADDRESS:-127.0.0.1}:${NEXTCLOUD_HTTP_PORT:-8083}:80"
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: "${MARIADB_DATABASE:?Set MARIADB_DATABASE in .env}"
      MYSQL_USER: "${MARIADB_USER:?Set MARIADB_USER in .env}"
      MYSQL_PASSWORD: "${MARIADB_PASSWORD:?Set MARIADB_PASSWORD in .env}"
      REDIS_HOST: redis
      NEXTCLOUD_ADMIN_USER: "${NEXTCLOUD_ADMIN_USER:?Set NEXTCLOUD_ADMIN_USER in .env}"
      NEXTCLOUD_ADMIN_PASSWORD: "${NEXTCLOUD_ADMIN_PASSWORD:?Set NEXTCLOUD_ADMIN_PASSWORD in .env}"
      NEXTCLOUD_TRUSTED_DOMAINS: "${NEXTCLOUD_TRUSTED_DOMAINS:?Set NEXTCLOUD_TRUSTED_DOMAINS in .env}"
      TZ: "${TZ:-Europe/Paris}"
    volumes:
      - nextcloud_data:/var/www/html
    networks:
      - nextcloud_net
    healthcheck:
      test:
        [
          "CMD",
          "php",
          "-r",
          "exit(@file_get_contents('http://127.0.0.1/status.php') === false ? 1 : 0);"
        ]
      interval: 15s
      timeout: 10s
      retries: 20
      start_period: 120s

  cron:
    image: "${NEXTCLOUD_IMAGE:?Set NEXTCLOUD_IMAGE in .env}"
    restart: unless-stopped
    entrypoint: /cron.sh
    depends_on:
      app:
        condition: service_healthy
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: "${MARIADB_DATABASE:?Set MARIADB_DATABASE in .env}"
      MYSQL_USER: "${MARIADB_USER:?Set MARIADB_USER in .env}"
      MYSQL_PASSWORD: "${MARIADB_PASSWORD:?Set MARIADB_PASSWORD in .env}"
      REDIS_HOST: redis
      TZ: "${TZ:-Europe/Paris}"
    volumes:
      - nextcloud_data:/var/www/html
    networks:
      - nextcloud_net

networks:
  nextcloud_net:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_network"
    driver: bridge

volumes:
  mariadb_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_mariadb_data"
  nextcloud_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_nextcloud_data"
```

## 4. Vérifier la configuration et démarrer

La validation ne démarre aucun conteneur :

```bash
sudo docker compose config --quiet
```

Une fois les erreurs corrigées, lance la stack :

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=80 app db redis cron
curl -fsS http://127.0.0.1:8083/status.php
```

Attends la fin de l'initialisation. Ouvre ensuite un tunnel depuis un autre
terminal de l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.4-nextcloud
vagrant ssh docker-lab-nextcloud -- -L 8083:127.0.0.1:8083
```

Visite <http://127.0.0.1:8083>, connecte-toi et crée des fichiers de test.
Redémarre `app` et vérifie que les données persistent.

## 5. Cycle de vie et données

```bash
sudo docker compose ps
sudo docker compose images
sudo docker compose logs -f app
sudo docker compose down
```

`down` conserve les volumes. Pour effacer la base et les fichiers du TP :

```bash
sudo docker compose down --volumes
```

N'expose pas Nextcloud en HTTP sur un réseau externe. Un usage réel nécessite
HTTPS, des domaines approuvés et des sauvegardes externes testées.
