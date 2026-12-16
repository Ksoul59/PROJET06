# PROJET06.3 — Construire Prometheus et Grafana avec Compose

Tu vas créer la stack, les fichiers de scrape et le provisionnement Grafana
directement dans la VM. Ne transfère aucun fichier depuis l'hôte.

## 1. Préparer la VM et les répertoires

Sur l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.3-prometheus-grafana
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-monitoring
```

Dans la VM :

```bash
sudo docker --version
sudo docker compose version
mkdir -p ~/monitoring-compose/prometheus
mkdir -p ~/monitoring-compose/grafana/provisioning/datasources
cd ~/monitoring-compose
```

## 2. Créer le `.env`

Crée les variables utilisées par les services :

```bash
nano .env
```

```dotenv
COMPOSE_PROJECT_NAME=monitoring-compose
PROMETHEUS_IMAGE=prom/prometheus:v3.2.1
GRAFANA_IMAGE=grafana/grafana:11.5.2
NODE_EXPORTER_IMAGE=prom/node-exporter:v1.9.0
CADVISOR_IMAGE=gcr.io/cadvisor/cadvisor:v0.51.0
MONITORING_BIND_ADDRESS=127.0.0.1
PROMETHEUS_PORT=9090
GRAFANA_PORT=3000
PROMETHEUS_RETENTION=15d
MONITORING_TZ=Europe/Paris
GRAFANA_ADMIN_USER=grafana-admin
GRAFANA_ADMIN_PASSWORD=REMPLACE_PAR_UN_SECRET_UNIQUE
GRAFANA_SECRET_KEY=REMPLACE_PAR_UN_AUTRE_SECRET
```

Remplace les deux valeurs secrètes par des valeurs uniques, puis protège le
fichier avec `chmod 600 .env`.

## 3. Créer la configuration Prometheus

Écris le fichier de configuration dans la VM :

```bash
nano prometheus/prometheus.yml
```

Configure un intervalle de scrape et d'évaluation de `15s`, puis déclare trois
jobs :

| Job | Cible |
|---|---|
| `prometheus` | `localhost:9090` |
| `node-exporter` | `node-exporter:9100` |
| `cadvisor` | `cadvisor:8080` |

Cette configuration permet à Prometheus de joindre les autres services par
leurs noms DNS Compose. Les exporters ne doivent pas publier leurs ports vers
l'hôte.

Exemple de structure YAML à saisir dans `prometheus/prometheus.yml` :

```yaml
---
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - "localhost:9090"
  - job_name: node-exporter
    static_configs:
      - targets:
          - "node-exporter:9100"
  - job_name: cadvisor
    static_configs:
      - targets:
          - "cadvisor:8080"
```

## 4. Écrire le fichier Compose complet

Crée le fichier Compose dans la VM :

```bash
nano compose.yaml
```

Nano ouvre un fichier vide. Saisis le Compose complet du bloc ci-dessous dans
`compose.yaml` en une seule fois. Ce fichier déclare toute la stack
Prometheus, les deux exporters et Grafana. Enregistre avec `Ctrl+O`, confirme
avec `Entrée`, puis quitte avec `Ctrl+X`.

### YAML complet de `compose.yaml`

Compose cette configuration dans `compose.yaml` dans la VM. Les montages
`prometheus/` et `grafana/` font référence aux fichiers que tu crées dans les
étapes voisines.

```yaml
---
services:
  prometheus:
    image: "${PROMETHEUS_IMAGE:?Set PROMETHEUS_IMAGE in .env}"
    restart: unless-stopped
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=${PROMETHEUS_RETENTION:-15d}"
      - "--web.enable-lifecycle"
    ports:
      - "${MONITORING_BIND_ADDRESS:-127.0.0.1}:${PROMETHEUS_PORT:-9090}:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks:
      - monitoring_net
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:9090/-/ready"]
      interval: 15s
      timeout: 5s
      retries: 10
      start_period: 20s

  node-exporter:
    image: "${NODE_EXPORTER_IMAGE:?Set NODE_EXPORTER_IMAGE in .env}"
    restart: unless-stopped
    pid: host
    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"
      - "--path.rootfs=/rootfs"
      - "--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - monitoring_net

  cadvisor:
    image: "${CADVISOR_IMAGE:?Set CADVISOR_IMAGE in .env}"
    restart: unless-stopped
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    networks:
      - monitoring_net

  grafana:
    image: "${GRAFANA_IMAGE:?Set GRAFANA_IMAGE in .env}"
    restart: unless-stopped
    depends_on:
      prometheus:
        condition: service_healthy
    ports:
      - "${MONITORING_BIND_ADDRESS:-127.0.0.1}:${GRAFANA_PORT:-3000}:3000"
    environment:
      GF_SECURITY_ADMIN_USER: "${GRAFANA_ADMIN_USER:?Set GRAFANA_ADMIN_USER in .env}"
      GF_SECURITY_ADMIN_PASSWORD: "${GRAFANA_ADMIN_PASSWORD:?Set GRAFANA_ADMIN_PASSWORD in .env}"
      GF_SECURITY_SECRET_KEY: "${GRAFANA_SECRET_KEY:?Set GRAFANA_SECRET_KEY in .env}"
      GF_USERS_ALLOW_SIGN_UP: "false"
      TZ: "${MONITORING_TZ:-Europe/Paris}"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    networks:
      - monitoring_net
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:3000/api/health"]
      interval: 15s
      timeout: 5s
      retries: 10
      start_period: 30s

networks:
  monitoring_net:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_network"
    driver: bridge

volumes:
  prometheus_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_prometheus_data"
  grafana_data:
    name: "${COMPOSE_PROJECT_NAME:?Set COMPOSE_PROJECT_NAME in .env}_grafana_data"
```

## 5. Provisionner la source de données Grafana

Crée le fichier :

```bash
nano grafana/provisioning/datasources/prometheus.yml
```

Déclare une source `Prometheus` de type `prometheus`, avec l'URL
`http://prometheus:9090`, en source par défaut et avec l'UID `prometheus`.
Grafana la chargera au démarrage depuis le montage Compose.

```yaml
---
apiVersion: 1

datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

## 6. Valider avant de démarrer

Vérifie d'abord la syntaxe et les variables de Compose :

```bash
sudo docker compose config --quiet
```

En cas d'erreur, corrige-la avant de démarrer. Après le premier démarrage,
vérifie aussi la configuration Prometheus avec `promtool check config`.

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=80 prometheus grafana node-exporter cadvisor
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:3000/api/health
```

Ouvre les tunnels depuis un autre terminal de l'hôte :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.3-prometheus-grafana
vagrant ssh docker-lab-monitoring -- -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090
```

Visite Grafana sur <http://127.0.0.1:3000> et Prometheus sur
<http://127.0.0.1:9090>. Dans Prometheus, vérifie dans **Status → Targets** que
les trois jobs sont UP. Dans Grafana, ajoute un tableau de bord avec une
requête `up`, puis une requête `container_memory_working_set_bytes`.

## 7. Cycle de vie

```bash
sudo docker compose stop
sudo docker compose start
sudo docker compose down
```

Ces commandes conservent les volumes. `sudo docker compose down --volumes`
les supprime et détruit les données de métriques et Grafana.
