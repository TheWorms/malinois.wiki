# Malinois

Malinois garde vos comptes de trackers privés en vie : il s'y connecte à intervalle régulier, relève vos
statistiques et vous prévient quand quelque chose change. Tout se règle depuis une interface web, dans un
conteneur Docker hébergé chez vous.

![Accueil](images/accueil.png)

## Par où commencer

1. [Installation](Installation) : `docker compose up -d`, et les réglages utiles.
2. [Premiers pas](Premiers-pas) : premier lancement, mot de passe, tour de l'interface.
3. [Ajouter un site](Ajouter-un-site) : l'assistant, en cinq étapes.

## Au quotidien

- [Tableau de bord](Tableau-de-bord) : accueil, sites, calendrier, statistiques, pages personnalisées.
- [Collecte](Collecte) : quand Malinois visite vos sites, et ce qu'il a fait.
- [Notifications](Notifications) : être prévenu au bon moment, par le bon canal.

## Pour aller plus loin

- [Connexion d'un site](Connexion-d-un-site) et [Statistiques d'un site](Statistiques-d-un-site).
- [Intégrations](Integrations) : Radarr, Sonarr et les autres outils *arr, rTorrent, qBittorrent.
- [Proxys et VPN](Proxys-et-VPN) : un proxy ou un VPN gluetun pour certains sites.
- [Sécurité et sauvegarde](Securite-et-sauvegarde).
- [Fonctionnement](Fonctionnement) : comment c'est construit.
- [FAQ](FAQ) : questions fréquentes et dépannage.

## Trois principes

- **Une seule connexion par visite.** Si elle échoue, Malinois ne réessaie pas tout seul : il vous le
  signale, pour ne pas faire bloquer votre compte.
- **Vos secrets restent sur le serveur.** Mots de passe, clés 2FA, cookies et clés d'API ne sont jamais
  renvoyés au navigateur.
- **Un site rattaché à un proxy n'est jamais visité en direct.** Si le proxy ne répond pas, la visite est
  annulée.
