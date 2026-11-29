**Configuration › Notifications** : pour chaque événement, choisissez où vous êtes prévenu.

![Notifications](images/notifications.png)

## Les événements

| Événement | Quand |
|---|---|
| Échec d'une visite | connexion refusée, session expirée, page illisible |
| Site injoignable | le site ne répond pas : réseau, délai, erreur serveur ou Cloudflare |
| Retour à la normale | un site en échec répond de nouveau |
| Ratio sous le minimum | d'après le seuil réglé site par site |
| Freeleech actif, invitations ouvertes | repérés sur la page du site, ou cochés à la main |
| Messages privés non lus | quand la collecte en remonte un |
| Changement de grade | comparé à la collecte précédente |
| Statistiques non lues | un champ suivi revient vide (souvent des cookies expirés) |
| Résumé de chaque collecte | un message après chaque collecte planifiée |
| Outils *arr et torrents | import par Radarr, Sonarr…, téléchargement terminé, indexeur Prowlarr en échec, disque presque plein |

## Les canaux

- **Cloche** : le centre de notifications du tableau de bord, avec l'historique sur 30 jours.
- **Navigateur** : une notification système, tant que Malinois est ouvert dans ce navigateur.
- **E-mail** (SMTP), **Telegram**, **webhook** (ntfy, Discord, Slack…).

Chaque canal a un bouton « Tester ».

## Sans bruit

- Une alerte n'est envoyée qu'une fois : pas de répétition tant que la situation ne change pas.
- Pendant que vous modifiez un site (tests de connexion), ses échecs intermédiaires ne sont pas signalés ;
  un échec qui dure plus de dix minutes l'est.
- Le bandeau de l'accueil se règle à part (Mon dashboard › Général).
