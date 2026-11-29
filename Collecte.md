Une **collecte** est le passage de Malinois sur tous vos sites actifs : une connexion par site, puis la
lecture des statistiques.

![Collecte](images/collecte.png)

## Planifier

**Configuration › Collecte** : chaque jour à l'heure choisie, tous les N jours, toutes les N heures, ou
certains jours de la semaine. La planification est écrite dans le crontab du conteneur, et recréée d'après vos réglages
à chaque démarrage. Les heures suivent le fuseau `TZ` du conteneur.

Les prochaines collectes sont affichées, calculées d'après le rythme choisi.

## Lancer une collecte maintenant

« Lancer une collecte maintenant » visite tous les sites tout de suite. Pour un seul site : fiche du
site › **Visiter**.

La collecte planifiée et les visites lancées depuis l'interface ne se croisent jamais : un verrou commun
les fait passer l'une après l'autre. Un test de connexion lancé pendant une collecte répond tout de suite
« collecte en cours » plutôt que d'attendre.

## Le journal

« Journal de la dernière collecte » montre ce qu'a fait la collecte, site par site. Les codes 2FA,
passkeys et jetons y sont masqués. Le mode **Live** le suit en direct.

## Désactiver un site

Fiche du site › **Désactiver** : le site n'est plus visité, et n'est plus compté comme « en échec » dans
les alertes.
