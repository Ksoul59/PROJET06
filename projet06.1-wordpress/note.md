# PROJET06.1 — WordPress avec Docker Compose

Dans cet exercice, tu crées le fichier Compose complet directement dans la
VM. Ne transfère pas de fichier depuis l'hôte.

## 1. Démarrer la VM

Sur l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.1-wordpress
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-wordpress
```

Dans la VM :

```bash
sudo docker --version
sudo docker compose version
mkdir -p ~/wordpress-compose
cd ~/wordpress-compose
```

## 2. Créer le fichier `.env`

Dans la VM, exécute `nano .env` puis saisis :

```dotenv
COMPOSE_PROJECT_NAME=wordpress-compose
MARIADB_IMAGE=mariadb:11.4
WORDPRESS_IMAGE=wordpress:7.1.5-php8.3-apache
WORDPRESS_CLI_IMAGE=wordpress:cli-php8.3
PHPMYADMIN_IMAGE=phpmyadmin:5.2.3-apache
WORDPRESS_BIND_ADDRESS=127.0.0.1
WORDPRESS_HTTP_PORT=8080
PHPMYADMIN_PORT=8081
DB_NAME=wordpress
DB_USER=wordpress
DB_PASSWORD=REMPLACE_PAR_UN_SECRET_UNIQUE
DB_ROOT_PASSWORD=REMPLACE_PAR_UN_AUTRE_SECRET
```

Remplace les deux mots de passe par des secrets différents, par exemple
générés avec `openssl rand -base64 32`. Enregistre avec `Ctrl+O`, confirme
avec `Entrée`, quitte avec `Ctrl+X`, puis protège le fichier :

```bash
chmod 600 .env
```

## 3. Créer tout le fichier Compose

Dans la VM, ouvre le fichier :

```bash
nano compose.yaml
```

Saisis le Compose complet ci-dessous dans ce fichier. C'est une seule stack :
MariaDB, WordPress, phpMyAdmin et l'outil WP-CLI optionnel.

```yaml
---
services:
  db:
    image: "${MARIADB_IMAGE:?Set MARIADB_IMAGE in .env}"
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: "${DB_NAME:?Set DB_NAME in .env}"
      MARIADB_USER: "${DB_USER:?Set DB_USER in .env}"
      MARIADB_PASSWORD: "${DB_PASSWORD:?Set DB_PASSWORD in .env}"
      MARIADB_ROOT_PASSWORD: "${DB_ROOT_PASSWORD:?Set DB_ROOT_PASSWORD in .env}"
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - wordpress_net
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  wordpress:
    image: "${WORDPRESS_IMAGE:?Set WORDPRESS_IMAGE in .env}"
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "${WORDPRESS_BIND_ADDRESS:-127.0.0.1}:${WORDPRESS_HTTP_PORT:-8080}:80"
    environment:
      WORDPRESS_DB_HOST: "db:3306"
      WORDPRESS_DB_NAME: "${DB_NAME:?Set DB_NAME in .env}"
      WORDPRESS_DB_USER: "${DB_USER:?Set DB_USER in .env}"
      WORDPRESS_DB_PASSWORD: "${DB_PASSWORD:?Set DB_PASSWORD in .env}"
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wordpress_net
    healthcheck:
      test:
        [
          "CMD",
          "php",
          "-r",
          "exit(@get_headers('http://127.0.0.1/', false, stream_context_create(['http' => ['follow_location' => 0, 'timeout' => 3]])) ? 0 : 1);"
        ]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 60s

  phpmyadmin:
    image: "${PHPMYADMIN_IMAGE:?Set PHPMYADMIN_IMAGE in .env}"
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "${WORDPRESS_BIND_ADDRESS:-127.0.0.1}:${PHPMYADMIN_PORT:-8081}:80"
    environment:
      PMA_HOST: db
      PMA_PORT: "3306"
      UPLOAD_LIMIT: "64M"
    networks:
      - wordpress_net

  wp-cli:
    image: "${WORDPRESS_CLI_IMAGE:?Set WORDPRESS_CLI_IMAGE in .env}"
    profiles:
      - tools
    user: "33:33"
    depends_on:
      db:
        condition: service_healthy
    working_dir: /var/www/html
    entrypoint: ["wp"]
    environment:
      WORDPRESS_DB_HOST: "db:3306"
      WORDPRESS_DB_NAME: "${DB_NAME:?Set DB_NAME in .env}"
      WORDPRESS_DB_USER: "${DB_USER:?Set DB_USER in .env}"
      WORDPRESS_DB_PASSWORD: "${DB_PASSWORD:?Set DB_PASSWORD in .env}"
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wordpress_net

networks:
  wordpress_net:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_network"
    driver: bridge

volumes:
  mariadb_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_mariadb_data"
  wordpress_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_wordpress_data"
```

Enregistre avec `Ctrl+O`, confirme avec `Entrée`, puis quitte Nano avec
`Ctrl+X`.

## 4. Valider et démarrer

La validation n'installe et ne démarre aucun conteneur :

```bash
sudo docker compose config --quiet
```

Si la commande affiche une erreur, corrige le YAML ou `.env`, puis valide à
nouveau. Quand la configuration est valide, démarre tous les services :

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=80 db wordpress phpmyadmin
curl -I http://127.0.0.1:8080
```

## 5. Accéder au site et essayer WP-CLI

Dans un autre terminal de l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.1-wordpress
vagrant ssh docker-lab-wordpress -- -L 8080:127.0.0.1:8080 -L 8081:127.0.0.1:8081
```

Garde le tunnel ouvert. Termine l'installation WordPress sur
<http://127.0.0.1:8080>. phpMyAdmin est disponible sur
<http://127.0.0.1:8081>.

Après l'installation WordPress, teste le service WP-CLI du profil `tools` :

```bash
sudo docker compose --profile tools run --rm wp-cli core version
sudo docker compose --profile tools run --rm wp-cli plugin list
```

## 6. Cycle de vie

Dans la VM :

```bash
sudo docker compose ps
sudo docker compose images
sudo docker compose logs -f wordpress
sudo docker compose stop
sudo docker compose start
sudo docker compose down
```

`down` conserve les volumes. Pour recommencer complètement le TP, supprime
aussi les volumes :

```bash
sudo docker compose down --volumes
```

Cette dernière commande efface la base et les fichiers du site. Ne l'utilise
que si tu veux vraiment réinitialiser le TP.
