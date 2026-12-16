# PROJET06 — Laboratoire Docker Compose

PROJET06 regroupe quatre mini-projets indépendants pour pratiquer Docker et
Docker Compose. Chaque projet possède sa propre VM Debian 13 avec Docker
Engine et Compose ; **aucun projet n'utilise Ansible**.

## Parcours

| Projet | VM Vagrant | Sujet | Guide |
|---|---|---|---|
| 06.1 | `docker-lab-wordpress` | WordPress, MariaDB et phpMyAdmin | [Guide WordPress](./projet06.1-wordpress/README.md) |
| 06.2 | `docker-lab-vaultwarden` | Coffre Vaultwarden | [Guide Vaultwarden](./projet06.2-vaultwarden/README.md) |
| 06.3 | `docker-lab-monitoring` | Prometheus, Grafana et exporters | [Guide Monitoring](./projet06.3-prometheus-grafana/README.md) |
| 06.4 | `docker-lab-nextcloud` | Nextcloud, MariaDB et Redis | [Guide Nextcloud](./projet06.4-nextcloud/README.md) |

## Utiliser une VM

Les commandes Vagrant se lancent depuis le dossier du mini-projet concerné.
Par exemple :

```bash
cd /home/ks/Documents/PROJETS/PROJET06/projet06.1-wordpress
vagrant status
vagrant up --provider=libvirt
vagrant ssh docker-lab-wordpress
```

Les VM disposent chacune de 1 vCPU et 2 Gio de mémoire. Les quatre démarrées
ensemble demandent environ 8 Gio de mémoire à l'hôte. Les fichiers de l'hôte
ne sont pas partagés avec les VM. Le but du TP est de créer directement dans
chaque VM les fichiers Compose et les configurations demandées ; ne les
transfère pas depuis le dossier du projet.

Chaque VM est indépendante. `vagrant destroy` dans un sous-projet détruit
uniquement sa VM ; les données présentes dans les volumes de cette VM seront
perdues.

## Accès aux applications

Les ports des applications sont liés à `127.0.0.1` dans leur VM. Les guides
expliquent comment ouvrir un tunnel SSH depuis l'hôte :

| Projet | Service(s) | Port(s) VM |
|---|---|---:|
| 06.1 | WordPress / phpMyAdmin | 8080 / 8081 |
| 06.2 | Vaultwarden | 8082 |
| 06.3 | Grafana / Prometheus | 3000 / 9090 |
| 06.4 | Nextcloud | 8083 |

N'expose pas ces services publiquement sans HTTPS, contrôle d'accès et
sauvegardes vérifiées.

## Données et secrets

- Crée les fichiers `.env` directement dans la VM ; ils contiennent des
  secrets et ne doivent jamais être ajoutés à Git.
- `docker compose down` arrête et supprime les conteneurs et le réseau, mais
  préserve les volumes.
- `docker compose down --volumes` supprime aussi les données persistantes.
  Cette opération est destructive.
- Les données stockées dans la VM ne sont pas une sauvegarde externe. Copie
  les sauvegardes hors de la VM et teste leur restauration.
