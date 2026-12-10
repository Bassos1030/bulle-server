# Serveur Bulle

Le serveur de traduction de l’app Bulle, compilé. Il traduit un chapitre en entier en même temps
(toutes les bulles en parallèle) et prépare les chapitres suivants, pour qu’ils s’ouvrent
instantanément dans l’app.

- Aucun secret dans ce dépôt : la clé Claude est envoyée par l’app à chaque demande et gardée en
  mémoire seulement ; le code d’accès est créé à l’installation, dans `.env` (non versionné).
- HTTPS automatique (Caddy, Let’s Encrypt), sur `<ip>.sslip.io` ou ton propre domaine.
- Un catalogue (« Rechercher un manga » dans l’app) : cherche un titre et lis-le sans rien
  installer d’autre. Il tourne sur le serveur (Suwayomi), jamais ouvert sur Internet.

## Installer (Ubuntu ou Debian)

```sh
git clone https://github.com/Bassos1030/bulle-server.git
cd bulle-server
./install.sh
```

Le script installe Docker si besoin, ouvre les ports 80 et 443, démarre le serveur et affiche
l’adresse et le code à saisir dans l’app (Réglages → Serveur Bulle).

Avec ton domaine (un enregistrement A vers la machine) : `BULLE_HOST=bulle.mondomaine.fr ./install.sh`.

Le catalogue est prêt quelques minutes après le démarrage (il installe ses sources : MangaDex,
Scan-Manga, Sushi-Scan…). Où il en est, dans `bulle-server` :
`sudo docker compose logs bulle | grep catalogue` (il est prêt à la ligne « catalogue: prêt »).
Les sites protégés par Cloudflare (Japscan…) demandent 2 Go de mémoire : le script les ouvre
seulement si la machine les a (`CLOUDFLARE=1 ./install.sh` pour forcer, `CLOUDFLARE=0` pour ne
pas les ouvrir).

## Mettre à jour

```sh
cd bulle-server && git pull && ./install.sh
```

Le code, les chapitres déjà traduits et le catalogue sont gardés. Une installation plus ancienne
reçoit le catalogue à cette mise à jour.
