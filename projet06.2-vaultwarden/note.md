# PROJET06.2 — Construire Vaultwarden avec Docker Compose

Dans ce TP, tu écris toi-même le fichier Compose dans la VM. Ne transfère pas
un Compose prêt à l'emploi depuis l'hôte.

## 1. Préparer la VM

Sur l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.2-vaultwarden
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-vaultwarden
```

Dans la VM :

```bash
sudo docker --version
sudo docker compose version
mkdir -p ~/vaultwarden-compose
cd ~/vaultwarden-compose
```

## 2. Créer les secrets

Génère un jeton réservé à l'administration :

```bash
openssl rand -base64 48
nano .env
```

Crée `.env` avec les variables suivantes. Remplace la valeur du jeton par la
valeur générée et protège le fichier :

```dotenv
COMPOSE_PROJECT_NAME=vaultwarden-compose
VAULTWARDEN_IMAGE=vaultwarden/server:1.33.2
VAULTWARDEN_BIND_ADDRESS=127.0.0.1
VAULTWARDEN_HTTP_PORT=8082
VAULTWARDEN_DOMAIN=http://127.0.0.1:8082
VAULTWARDEN_SIGNUPS_ALLOWED=true
VAULTWARDEN_INVITATIONS_ALLOWED=true
VAULTWARDEN_SHOW_PASSWORD_HINT=false
VAULTWARDEN_TZ=Europe/Paris
VAULTWARDEN_ADMIN_TOKEN=COLLE_ICI_LE_JETON_ALEATOIRE
```

```bash
chmod 600 .env
```

Utilise uniquement des comptes et des données fictives. Ne réutilise pas le
jeton comme mot de passe maître.

## 3. Écrire `compose.yaml`

```bash
nano compose.yaml
```

Nano ouvre un fichier vide. Saisis tout le fichier Compose dans le bloc
ci-dessous en une seule fois. Il déclare le service, son réseau, son volume et
son healthcheck. Enregistre avec `Ctrl+O`, confirme avec `Entrée`, puis quitte
Nano avec `Ctrl+X`.

### Fichier Compose complet

Saisis tout ce bloc dans `compose.yaml` comme un seul fichier :

```yaml
---
services:
  vaultwarden:
    image: "${VAULTWARDEN_IMAGE:?Set VAULTWARDEN_IMAGE in .env}"
    restart: unless-stopped
    ports:
      - "${VAULTWARDEN_BIND_ADDRESS:-127.0.0.1}:${VAULTWARDEN_HTTP_PORT:-8082}:80"
    environment:
      DOMAIN: "${VAULTWARDEN_DOMAIN:?Set VAULTWARDEN_DOMAIN in .env}"
      ADMIN_TOKEN: "${VAULTWARDEN_ADMIN_TOKEN:?Set VAULTWARDEN_ADMIN_TOKEN in .env}"
      SIGNUPS_ALLOWED: "${VAULTWARDEN_SIGNUPS_ALLOWED:-true}"
      INVITATIONS_ALLOWED: "${VAULTWARDEN_INVITATIONS_ALLOWED:-true}"
      SHOW_PASSWORD_HINT: "${VAULTWARDEN_SHOW_PASSWORD_HINT:-false}"
      TZ: "${VAULTWARDEN_TZ:-Europe/Paris}"
    volumes:
      - vaultwarden_data:/data
    networks:
      - vaultwarden_net
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:80/alive"]
      interval: 15s
      timeout: 5s
      retries: 10
      start_period: 20s

networks:
  vaultwarden_net:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_network"
    driver: bridge

volumes:
  vaultwarden_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_data"
```

Enregistre avec `Ctrl+O`, confirme avec `Entrée`, puis quitte Nano avec
`Ctrl+X`.

Valide sans lancer de conteneur :

```bash
sudo docker compose config --quiet
```

En cas d'erreur, vérifie l'indentation, les noms de variables et la syntaxe
`${VARIABLE}`.

## 4. Démarrer et vérifier

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=80 vaultwarden
curl -fsS http://127.0.0.1:8082/alive && echo
```

Dans un autre terminal de l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.2-vaultwarden
vagrant ssh docker-lab-vaultwarden -- -L 8082:127.0.0.1:8082
```

Visite <http://127.0.0.1:8082>, crée un compte de test, puis désactive les
inscriptions dans `.env` en mettant
`VAULTWARDEN_SIGNUPS_ALLOWED=false`. Applique le changement avec
`sudo docker compose up -d`.

L'administration se trouve sur <http://127.0.0.1:8082/admin> et nécessite le
jeton configuré. Le tunnel localhost est réservé au laboratoire ; ne publie
pas Vaultwarden en HTTP sur Internet.

## 5. Observer la persistance et arrêter

```bash
sudo docker volume ls
sudo docker compose stop
sudo docker compose start
sudo docker compose down
```

`down` conserve le volume. Pour effacer entièrement le coffre de test :

```bash
sudo docker compose down --volumes
```

Cette dernière commande détruit définitivement la base et les données du
volume.
