# PROJET06.3 — Prometheus et Grafana avec Docker Compose

Ce mini-projet rassemble quatre services Compose : Prometheus collecte les
métriques de la VM, Node Exporter et cAdvisor ; Grafana les présente avec une
source de données configurée depuis un fichier créé dans la VM et un tableau
de bord que tu construis dans l'interface Grafana.

## Services et ports

| Service | Rôle | Port VM |
|---|---|---:|
| Prometheus | Collecte et règles d'alerte | 9090 |
| Grafana | Exploration et tableaux de bord | 3000 |
| Node Exporter | Métriques système de la VM | réseau Compose |
| cAdvisor | Métriques des conteneurs | réseau Compose |

Node Exporter et cAdvisor lisent des informations système de la VM afin de
produire les métriques. Les ports web sont liés à `127.0.0.1` dans la VM.

## Démarrer le TP

Depuis ce dossier sur l'hôte :

```bash
vagrant status
vagrant up --provider=libvirt
```

Suis [la procédure guidée](./note.md) pour créer toi-même, dans la VM, le
Compose, la configuration Prometheus et la source de données Grafana. Le
provisionnement de la VM installe Docker, mais ne démarre pas les applications.

Les données Prometheus et Grafana résident dans des volumes Docker.
`docker compose down` les conserve ; `docker compose down --volumes` les détruit.
