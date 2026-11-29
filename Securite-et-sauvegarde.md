## Mot de passe et double authentification

**Configuration › Sécurité.**

- **Mot de passe** : changer le mot de passe demande l'actuel (et le code 2FA s'il est actif) ; toutes
  les autres sessions sont alors fermées.
- **Double authentification (2FA)** : l'activer demande le mot de passe ; scannez le secret dans votre
  application, puis confirmez avec un code. Activer ou désactiver la 2FA ferme les autres sessions.
- Les essais de connexion sont limités par adresse : un autre poste qui multiplie les échecs ne peut pas
  vous bloquer.

![Sécurité](images/securite.png)

## HTTPS

Le plus simple est de placer Malinois derrière votre reverse proxy (Traefik, Caddy, nginx Proxy
Manager…), qui gère le certificat. Malinois peut aussi chiffrer lui-même l'accès, avec un **certificat
auto-signé** généré sur place ou un certificat **importé** ; publiez alors le port `443` du conteneur.
Malinois réécrit sa configuration nginx et revient à l'ancienne si elle est refusée.

## Sauvegarde

**Mon dashboard › Général › Sauvegarde de Malinois** : sites, réglages, notifications, intégrations et
proxys dans un fichier.

- **Sans les secrets** : le fichier peut se garder n'importe où.
- **Avec les secrets** : chiffré (AES-256, PBKDF2) par une phrase de passe que vous choisissez.
  Télécharger ou restaurer une sauvegarde avec secrets demande votre mot de passe de Malinois (et le code
  2FA) : une session ouverte ne suffit pas.

La restauration montre d'abord un aperçu, copie l'état actuel sur le serveur, et revient en arrière si
elle échoue en cours de route.

![Général](images/general.png)

## Ce que Malinois protège

- Mots de passe, clés 2FA, cookies, clés d'API et mots de passe de proxy **ne sortent jamais** vers le
  navigateur, ni dans les journaux.
- Un secret **ne suit jamais** une autre adresse : changer l'adresse d'un site, d'un outil ou d'un canal
  oblige à le ressaisir.
- Les requêtes qui modifient quelque chose doivent venir de la page du tableau de bord elle-même.
- Le tableau de bord n'est ouvert qu'aux réseaux choisis (`MAL_LAN_CIDR`), et ne s'affiche pas dans le
  cadre d'une autre page.
