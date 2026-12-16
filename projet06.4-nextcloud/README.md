# PROJET06.4 — Nextcloud avec Docker Compose

Cette stack Compose fait fonctionner Nextcloud avec MariaDB, Redis et un
service cron sur sa VM Debian 13 dédiée.

## Services et ports

| Service | Rôle | Port VM |
|---|---|---:|
| `app` | Nextcloud avec Apache | 8083 |
| `db` | MariaDB, réseau Compose privé | aucun port publié |
| `redis` | Cache et verrouillage de fichiers | aucun port publié |
| `cron` | Tâches de fond Nextcloud | aucun port publié |

Les fichiers et la base sont stockés dans des volumes Docker nommés. Le port
HTTP est lié à `127.0.0.1` dans la VM.

## Démarrer le TP

Depuis ce dossier sur l'hôte :

```bash
vagrant status
vagrant up --provider=libvirt
```

Puis suis [la procédure détaillée](./note.md) pour écrire le Compose et le
`.env` directement dans la VM. Ne transfère aucun fichier prêt à l'emploi.
`docker compose down` préserve les volumes tandis que
`docker compose down --volumes` détruit les données.
