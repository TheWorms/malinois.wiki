Malinois s'installe avec **Docker Compose**, sur n'importe quelle machine Linux qui a Docker (serveur,
NAS, mini-PC…).

## Démarrer

```bash
git clone https://github.com/TheWorms/malinois.git
cd malinois
docker compose up -d --build
```

La construction télécharge le moteur de visite ([tracker-autovisit](https://github.com/lol-powa/tracker-autovisit))
à une version précise, vérifie son empreinte, puis y applique les correctifs de Malinois. Elle s'arrête
si l'un d'eux ne s'applique pas.

Ouvrez ensuite `http://<votre-machine>:8080` et suivez les [Premiers pas](Premiers-pas).

## Réglages

Tout se règle dans `docker-compose.yml`.

| Réglage | Rôle | Par défaut |
|---|---|---|
| `ports: "8080:80"` | port du tableau de bord | `8080` |
| `ports: "8443:443"` | HTTPS, une fois activé dans Configuration › Sécurité | désactivé |
| `TZ` | fuseau horaire : les collectes planifiées suivent cette heure | `Europe/Paris` |
| `MAL_LAN_CIDR` | réseaux autorisés à ouvrir le tableau de bord, séparés par des espaces (les autres adresses sont refusées) | `10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 127.0.0.0/8` |
| `INSTALL_PLAYWRIGHT` (argument de build) | `"1"` installe le navigateur invisible (Firefox), utile pour les sites à captcha invisible ou construits en JavaScript ; l'image grossit d'environ 700 Mo | `"0"` |

### Le solveur Cloudflare

Pour les sites protégés par un défi Cloudflare, lancez aussi le solveur
([Byparr](https://github.com/ThePhaseless/Byparr)) :

```bash
docker compose --profile solveur up -d
```

Il partage le réseau du conteneur Malinois : il y répond sur `127.0.0.1:8191`, l'adresse qu'utilise
l'option « Solveur Cloudflare » des sites. Pour FlareSolverr à la place, remplacez l'image du service
`solveur` par `ghcr.io/flaresolverr/flaresolverr:latest`.

Pour ne pas avoir à répéter `--profile solveur`, créez à côté de `docker-compose.yml` un fichier `.env`
contenant `COMPOSE_PROFILES=solveur` : les commandes `docker compose` le prennent alors en compte.

## Les données

Deux volumes Docker :

| Volume | Contenu |
|---|---|
| `malinois-data` (`/opt/tracker-autovisit/data`) | sites, cookies, réglages, notifications, intégrations, proxys, mot de passe, certificats, historique des relevés |
| `malinois-web` (`/var/www/autovisit`) | l'interface ; vos icônes de sites et votre logo y restent d'une version à l'autre |

Pour une copie de vos réglages, utilisez plutôt la **sauvegarde de Malinois** (Mon dashboard ›
Général), chiffrée si elle contient les secrets : voir [Sécurité et sauvegarde](Securite-et-sauvegarde).

## Mettre à jour

```bash
git pull
docker compose build --pull
docker compose up -d
```

`--pull` fait reprendre la dernière image de base (Python et Debian) : c'est ainsi que les correctifs de
sécurité du système arrivent dans le conteneur, qui ne se met jamais à jour tout seul. Vos données restent
dans les volumes. La planification de la collecte est recréée au démarrage d'après
vos réglages. Si vous utilisez le solveur, ajoutez `--profile solveur` (ou le fichier `.env` ci-dessus) :
recréé avec Malinois, il en retrouve le réseau.

## HTTPS

Deux possibilités :

- **derrière votre reverse proxy** (Traefik, Caddy, nginx Proxy Manager…), qui gère le certificat : le
  plus simple pour un accès depuis l'extérieur ;
- **dans Malinois** : Configuration › Sécurité › HTTPS, avec un certificat auto-signé ou importé, et le
  port `443` publié. Let's Encrypt n'est pas disponible dans l'image.

## En cas de blocage

- **Mot de passe oublié** :
  `docker exec malinois rm /opt/tracker-autovisit/data/auth.json && docker restart malinois`, puis
  définissez un nouveau mot de passe. Vos sites et réglages sont gardés. Malinois reste fermé tant que ce
  fichier est illisible : il ne s'ouvre jamais sans mot de passe par accident.
- **Le tableau de bord ne s'affiche pas** : `docker logs malinois`. Une page « 403 Forbidden » veut dire
  que votre poste n'est pas dans `MAL_LAN_CIDR`.
- **État du conteneur** : `docker ps` indique s'il est en bonne santé (le service web est vérifié toutes
  les 30 secondes).
