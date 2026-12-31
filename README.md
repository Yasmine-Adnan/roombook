# RoomBook

API de réservation de salles mise en conteneurs avec Docker Compose (TP Docker Compose, module DevOps).

## Lancer le projet

```bash
git clone https://github.com/Yasmine-Adnan/roombook.git && cd roombook
cp .env.example .env
docker compose up -d --build
```

Avant la troisième commande, remplacez les valeurs factices du fichier `.env`.
L'application répond ensuite sur <http://localhost:8000/salles>.

## Architecture

| Service | Image | Réseaux | Port publié |
|---|---|---|---|
| `proxy` | `nginx:alpine` | frontend | 8000 |
| `api` | construite depuis `./api` | frontend, backend | aucun |
| `db` | `postgres:16` (volume `pgdata`) | backend | aucun |
| `cache` | `redis:7-alpine` (volume `redisdata`) | backend | aucun |
| `adminer` | `adminer` (profil `outils`) | backend | 8080 |

Le proxy ne partage aucun réseau avec `db` et `cache` : il ne peut pas les joindre.

## Commandes utiles

```bash
docker compose ps                                                # état et santé des services
docker compose --profile outils up -d                            # ajouter Adminer sur http://localhost:8080
docker compose up -d --scale api=3 && docker compose restart proxy  # trois copies de l'API
docker compose down                                              # arrêter en gardant les données
docker compose down -v                                           # arrêter et effacer les données
```

Dans Adminer : système PostgreSQL, serveur `db`, puis les identifiants du fichier `.env`.

## Publier l'image

```bash
docker login
docker compose build
docker compose push api
```
