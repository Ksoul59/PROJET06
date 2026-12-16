# PROJET06.1 — WordPress avec Docker Compose

Ce mini-projet pratique Docker Compose avec une stack WordPress, MariaDB,
phpMyAdmin et un service WP-CLI optionnel. La VM Debian 13 est dédiée à
WordPress et contient déjà Docker Engine et Compose.

## Services et ports

| Service | Rôle | Port VM |
|---|---|---:|
| `wordpress` | Site WordPress | 8080 |
| `db` | MariaDB, réseau Compose privé | aucun port publié |
| `phpmyadmin` | Administration MariaDB | 8081 |
| `wp-cli` | Commandes WordPress ponctuelles, profil `tools` | aucun port |

Les deux ports web écoutent uniquement sur `127.0.0.1` dans la VM. Pour les
ouvrir sur le poste hôte, utilise un tunnel SSH. Les données de la base et du
site sont conservées dans des volumes Docker nommés.

## Démarrer le TP

Depuis ce dossier, vérifie la VM puis connecte-toi :

```bash
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-wordpress
```

Si la VM est déjà démarrée, `vagrant up` ne la recrée pas. Suis ensuite
[la procédure pratique](./note.md) : tu y écriras toi-même le fichier
`compose.yaml` et le `.env` directement dans la VM. Ne transfère aucun fichier
Compose depuis l'hôte.

N'utilise pas les identifiants de démonstration ni des mots de passe personnels.
Ne publie pas phpMyAdmin ou WordPress sur un réseau externe sans sécurisation
appropriée.
