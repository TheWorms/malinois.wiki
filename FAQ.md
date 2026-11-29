## Un site est « en échec »

Ouvrez sa fiche, puis **Connexion** et **Tester** : le journal du test dit ce que le site a répondu.

- *Page de connexion reçue* : la session a expiré. En mode cookies, reconnectez-vous dans votre
  navigateur (« Se souvenir de moi » coché) et recollez les cookies.
- *Cloudflare* : essayez « Cloudflare léger », puis le navigateur invisible, puis le solveur.
- *Code 2FA refusé* : vérifiez l'heure du conteneur, et que la clé est bien la clé secrète (base32), pas
  un code à 6 chiffres.

Malinois ne réessaie jamais tout seul : deux échecs de suite peuvent bloquer un compte.

## « Aucun cookie reconnu dans le texte collé »

Copiez le bloc depuis `F12 → Réseau → une page du site → Cookies → « Copier tout »` (requête ou réponse),
ou depuis `Stockage → Cookies`. Les cookies expirés sont ignorés.

## Une statistique reste vide

La page du site a peut-être changé. Rouvrez **Choisir les statistiques** et recliquez la valeur.

## Je n'arrive plus à me connecter au tableau de bord

`docker exec malinois rm /opt/tracker-autovisit/data/auth.json && docker restart malinois`, puis
définissez un nouveau mot de passe. Vos sites et réglages sont gardés.

## « 403 Forbidden » en ouvrant le tableau de bord

Votre poste n'est pas dans les réseaux autorisés : ajoutez sa plage à `MAL_LAN_CIDR` dans
`docker-compose.yml`, puis `docker compose up -d`.

Derrière un reverse proxy, Malinois voit l'adresse du proxy et non celle de votre poste : le filtre
réseau porte alors sur le proxy, et c'est le mot de passe (avec la double authentification) qui protège
l'accès.

## Les notifications du navigateur n'arrivent pas

Elles demandent HTTPS (ou `localhost`), l'autorisation du navigateur, et Malinois ouvert dans un onglet.
La carte « Navigateur » de Notifications dit précisément ce qui manque.

## Combien de temps dure une collecte ?

Quelques secondes par site ; 20 à 30 secondes pour un site qui passe par le navigateur invisible.

## « Solveur Cloudflare » ou « navigateur invisible » échouent tout de suite

Le solveur se lance avec `docker compose --profile solveur up -d` ; le navigateur invisible demande une
image construite avec `INSTALL_PLAYWRIGHT: "1"`. Voir [Installation](Installation).

## « 429 Too Many Requests » pendant la construction

Docker Hub limite les téléchargements anonymes depuis une même adresse. Attendez une heure, connectez-vous
(`docker login`), ou prenez l'image de base sur un miroir : dans `docker-compose.yml`, décommentez la
ligne `PYTHON_IMAGE: mirror.gcr.io/library/python:3.12-slim-bookworm`, puis relancez
`docker compose up -d --build`.

## Les collectes ne partent pas à la bonne heure

Elles suivent le fuseau `TZ` du conteneur (`Europe/Paris` par défaut) : réglez-le dans
`docker-compose.yml`.
