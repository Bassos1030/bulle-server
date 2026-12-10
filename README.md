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

## Le catalogue

Le catalogue est prêt quelques minutes après le démarrage : il installe ses sites un par un, une
cinquantaine en tout. En français d’abord (MangaDex, Sushi-Scan, Anime-Sama, MangaFire,
Mangakawaii, Poseidon Scans, FMTeam…), puis les grands sites anglais (Asura Scans, Weeb Central,
Flame Comics, MangaFox…). Chacun a été essayé pour de vrai avant d’être choisi : liste des
populaires, recherche, chapitres et pages.

Où il en est, dans `bulle-server` : `sudo docker compose logs bulle | grep catalogue`

- « catalogue: 12 à installer, une à la fois », puis « catalogue: fr.sushiscan installée (2/12) » :
  il avance ;
- « … non installée (…) : nouvel essai à la fin », puis « … toujours non installée (…) : nouvel
  essai demain » : ce site n’a pas pu être téléchargé, le serveur réessaie tout seul chaque jour ;
- « catalogue: prêt, 40/40 extensions installées » : tout est là.

Les sites protégés par Cloudflare (Japscan, AstralManga, Kagane… neuf en tout) demandent 2 Go de
mémoire : le script les ouvre seulement si la machine les a (`CLOUDFLARE=1 ./install.sh` pour
forcer, `CLOUDFLARE=0` pour ne pas les ouvrir). Sans cela, ils ne sont pas proposés dans l’app, et
le journal le dit (« FlareSolverr est désactivé : 9 sites protégés par Cloudflare attendent »).

### Choisir les sites (facultatif)

Ajoute une ligne `CATALOG_EXTENSIONS=` dans le fichier `.env` de `bulle-server`, puis relance
`./install.sh`. Les sites se nomment comme leur extension Tachiyomi (dépôt Keiyoushi), par la fin
de son nom : `fr.japscan`, `all.mangadex`, `en.asurascans`…

- absente ou vide : la liste par défaut ;
- `CATALOG_EXTENSIONS=+fr.lelscanvf, +en.mangahere` : la liste par défaut, plus ces sites ;
- `CATALOG_EXTENSIONS=-en.mangago, -all.mangataro` : la liste par défaut, sans ces sites ;
- `CATALOG_EXTENSIONS=all.mangadex, fr.sushiscan` : seulement ces sites, à la place de la liste.

Rien n’est jamais désinstallé : un site de la liste par défaut enlevé (avec `-`, ou absent de ta
propre liste) n’est plus proposé dans l’app mais reste installé ; une extension ajoutée à la main
dans Suwayomi reste là, proposée elle aussi. Un site nommé ici est installé même s’il est protégé
par Cloudflare (il ne marchera qu’avec FlareSolverr).

## Mettre à jour

```sh
cd bulle-server && git pull && ./install.sh
```

Le code, les chapitres déjà traduits et le catalogue sont gardés. Une installation plus ancienne
reçoit le catalogue à cette mise à jour.
