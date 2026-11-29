Malinois lit vos statistiques sur la page que reçoit la collecte : upload, download, ratio, bonus,
torrents en seed, grade, et tout ce que vous voulez suivre en plus (invitations, jetons freeleech,
réputation…).

## Trackers préréglés

Une quarantaine de trackers sont connus : leurs statistiques sont réglées d'avance. Pour les autres,
deux outils.

## Choisir les statistiques (le plus simple)

Fiche du site › **Statistiques**. Malinois relève la page (une visite réelle, avec votre session) et
l'affiche, rendue inoffensive : pas de script, pas de requête vers le site, pas de passkey visible.
Cliquez une valeur, puis dites ce que c'est.

![Choisir les statistiques](images/selecteur.png)

Pour chaque valeur, Malinois écrit une règle et la vérifie sur la page : elle doit redonner exactement la
valeur cliquée, **au même endroit** (un upload et un download égaux sur un compte neuf ne sont pas
confondus). Une valeur sans étiquette écrite, précédée d'une icône, s'ancre sur cette icône.

Si les statistiques sont sur une autre page que l'accueil (page de profil), indiquez son adresse en haut
à droite et relevez-la.

## L'inspecteur (avancé)

Fiche du site › **Inspecter** (mode avancé, dans Mon dashboard › Général). Il montre exactement ce que
reçoit la collecte, et les règles des statistiques, modifiables à la main. Un assistant écrit une règle à
partir du texte qui précède la valeur.

![Inspection](images/inspection.png)

## Quand une statistique n'est plus lue

Une notification « statistiques non lues » le signale (souvent une session expirée, ou une page du site
qui a changé). Rouvrez « Choisir les statistiques » et recliquez la valeur.
