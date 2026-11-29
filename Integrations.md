**Configuration › Connexions › Intégrations** : reliez vos outils pour afficher leurs informations sur le
tableau de bord. Les blocs d'un outil n'apparaissent qu'une fois l'outil relié.

![Intégrations](images/integrations.png)

## Outils *arr

| Outil | Ce que Malinois affiche |
|---|---|
| Radarr | derniers films ajoutés, films manquants, file d'attente, recherche et ajout |
| Sonarr | derniers épisodes, épisodes manquants, file d'attente, recherche et ajout |
| Lidarr, Readarr, Whisparr | derniers imports, manquants, file d'attente |
| Prowlarr | indexeurs en échec |
| Bazarr | sous-titres manquants |

Il faut l'adresse de l'outil et sa clé d'API (Paramètres › Général de l'outil). La clé reste sur le
serveur et ne suit pas un changement d'adresse.

## Clients torrent

- **rTorrent / ruTorrent** (XML-RPC par le greffon httprpc de ruTorrent)
- **qBittorrent** (interface web, API v2)

Affichage seul : torrents en cours, terminés, en seed, et pour chaque tracker ses torrents les plus
seedés. Malinois n'ajoute ni ne retire jamais de torrent.
