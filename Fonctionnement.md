## Les pièces

Un seul conteneur, trois processus tenus par supervisord :

```
 navigateur ──► nginx (:80, :443) ──► interface (index.html, login.js, addsite.js)
                  │
                  └──► web-api.py (127.0.0.1:8099) ──► volume malinois-data (sites, réglages, secrets, statut)
                                     │
                                     └──► autovisit.py ──► trackers (direct, proxy ou VPN)
 cron ────────────────────────────────┘   (collecte planifiée, puis évaluation des alertes)
```

Le solveur Cloudflare (facultatif) tourne dans un conteneur à part qui partage le réseau de Malinois.

- **tracker-autovisit** (`autovisit.py`) : le moteur de lol-powa, qui se connecte aux trackers et
  relève les statistiques. Malinois ne le redistribue pas : l'image le télécharge à la construction, à
  une version précise dont l'empreinte est vérifiée.
- **Correctifs du moteur**, appliqués à la construction de l'image : 2FA en plusieurs étapes, cookies et navigateur
  invisible, détection de Cloudflare et des sessions expirées, inspection des pages, proxys par site,
  statut écrit d'un seul coup. S'ils ne s'appliquent plus (nouvelle version du moteur), une garde retire
  de la collecte les sites rattachés à un proxy (jamais en direct), et la construction s'arrête.
- **web-api.py** : l'API de l'interface (sites, tests, statistiques, notifications, intégrations,
  proxys, sauvegarde, HTTPS), l'écriture de la configuration nginx et du crontab, la veille des outils
  *arr (toutes les 10 minutes).
- **nginx** : sert l'interface, protège `addsite.js` par une vérification de session
  (`auth_request`), n'accepte que la plage réseau choisie.

## Les données

Tout est dans le volume `malinois-data` (`/opt/tracker-autovisit/data`) : un fichier par site (`sites.d/`), les cookies
(`cookies/`), les réglages, les notifications, les intégrations, les proxys, l'authentification,
l'historique des relevés (`history.db`, lu seulement) et le statut de la dernière collecte. Les fichiers
qui contiennent des secrets sont lisibles par root seul, et tous sont écrits d'un seul coup (fichier
temporaire puis remplacement) : une coupure laisse l'ancienne version.

## Une visite

1. La collecte (ou un clic) lance `autovisit.py` pour un site, sous un verrou commun : jamais deux
   visites en même temps.
2. Si le site passe par un proxy ou un VPN, celui-ci doit répondre ; sinon la visite est annulée.
3. Une seule connexion : formulaire, cookies ou clé, code 2FA généré si besoin.
4. Lecture des statistiques sur la page ; le résultat entre dans le statut et l'historique.
5. Évaluation des alertes, une seule à la fois, sans répétition.
