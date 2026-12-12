Dans **Configuration › Mes sites**, ouvrez un site, puis **Connexion** : la page « Connexion de … »
permet de tout modifier. Un test (une seule connexion) vérifie vos changements ; rien n'est modifié avant
« Enregistrer ». Quitter la page sans enregistrer annule l'essai.

![Connexion d'un site](images/connexion-site.png)

## Le site

Nom affiché et domaine. Changer de domaine ne fait **pas** suivre le mot de passe, la clé 2FA, la clé
d'API ni les cookies vers la nouvelle adresse : il faut les ressaisir. C'est voulu : un secret ne part jamais vers une
autre destination que celle où il a été saisi.

## La connexion

- **Identifiant et mot de passe** : le mot de passe reste inchangé si le champ est laissé vide.
- **Cookies de session** : la page indique la date du dernier import et signale une session probablement
  expirée (la dernière visite a reçu la page de connexion). Recollez alors des cookies récents.
- **Clé d'API** : la clé enregistrée est gardée si le champ reste vide. **Chercher de nouveau** retrouve
  l'API si le site l'a changée (avec la clé enregistrée) ; les statistiques déjà choisies sont gardées
  tant que l'adresse de l'API ne change pas. Passer à une autre méthode retire la clé à l'enregistrement.
- **2FA** : un interrupteur ; une clé enregistrée est gardée si le champ reste vide ; couper la 2FA retire
  la clé.

## Réglages avancés

| Réglage | À quoi il sert |
|---|---|
| Plateforme | formulaire classique, UNIT3D / Laravel, Gazelle, ASP.NET, XenForo, Symfony, API JSON |
| Vérifier la connexion par | détection automatique, un mot-clé de la page, ou un texte de l'adresse |
| Page de connexion / page visitée | le chemin du formulaire ; en mode cookies, la page qu'on ne voit que connecté |
| Cloudflare léger | imite l'empreinte réseau de Firefox (curl_cffi) |
| Navigateur invisible | Firefox sans fenêtre (Playwright) : captcha invisible, pages construites en JavaScript. Demande une image construite avec `INSTALL_PLAYWRIGHT: "1"` |
| Solveur Cloudflare | Byparr ou FlareSolverr (profil `solveur` du docker-compose) ; exclut « Cloudflare léger » |
| Règles des statistiques | les expressions qui lisent les valeurs (voir [Statistiques d'un site](Statistiques-d-un-site)) |

## Les autres réglages du site

La fiche du site (« Réglages de … ») regroupe aussi l'affichage, les alertes propres au site (ratio
minimum, site injoignable, freeleech, invitations), la **connexion réseau** (directe, proxy ou VPN), une
note libre et les actions : visiter maintenant, statistiques, désactiver la collecte, supprimer.

![Réglages d'un site](images/fiche-site.png)
