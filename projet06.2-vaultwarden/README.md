# PROJET06.2 — Vaultwarden avec Docker Compose

Déploie un coffre de mots de passe Vaultwarden sur sa VM Debian 13 dédiée.
L'exercice porte sur un service Compose, la configuration par variables
d'environnement, la persistance dans un volume et les précautions d'accès.

## Démarrer le TP

Depuis ce dossier sur l'hôte :

```bash
vagrant status
vagrant up --provider=libvirt
```

La VM contient déjà Docker Engine et Compose. Suis ensuite
[la procédure détaillée](./note.md) pour écrire le fichier Compose et le
`.env` directement dans la VM, puis lancer le service. Ne transfère pas de
fichier prêt à l'emploi depuis l'hôte.

## Accès et sécurité

Vaultwarden écoute sur `127.0.0.1:8082` dans la VM. Accède-y depuis le poste
hôte avec le tunnel SSH expliqué dans le guide. Le tunnel fournit le contexte
sécurisé nécessaire au navigateur sur `127.0.0.1`.

Le coffre contient des données particulièrement sensibles : utilise des
comptes de test, génère un `ADMIN_TOKEN` long et unique, puis désactive les
inscriptions après la création du compte de laboratoire. N'expose pas ce
service publiquement en HTTP.

Les données sont persistées dans un volume Docker nommé. `docker compose down`
le conserve ; `docker compose down --volumes` l'efface.
