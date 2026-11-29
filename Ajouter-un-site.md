**Sites › Ajouter un site** (ou **Configuration › Mes sites › Ajouter un site**) ouvre un assistant en
cinq étapes. Rien n'est enregistré avant la dernière.

![Assistant d'ajout](images/assistant-ajout.png)

## 1. Le site

Tapez l'adresse du tracker, ou son nom s'il fait partie des trackers connus (une quarantaine) : la
connexion et les statistiques sont alors préréglées. Malinois vérifie que le site répond (une visite de
la page d'accueil, sans connexion).

Si vous utilisez des [proxys ou un VPN](Proxys-et-VPN), choisissez dès cette étape par lequel le site
doit passer : la vérification et le test passent déjà par lui.

## 2. La connexion

Deux méthodes :

- **Identifiant et mot de passe** : Malinois remplit le formulaire de connexion du site, comme vous.
- **Cookies de session** : pour les sites à captcha, Cloudflare ou 2FA bloquants. Connectez-vous dans
  votre navigateur (« Se souvenir de moi » coché), puis copiez les cookies :
  `F12 → Réseau → une page du site → Cookies → « Copier tout »` et collez le bloc tel quel. Le JSON de
  Firefox (cookies de la requête ou de la réponse), un tableau copié ou un en-tête `Cookie:` sont
  acceptés. Gardez le User-Agent du navigateur d'où viennent les cookies.

Si le site demande un **code 2FA**, collez la **clé secrète** (base32) de votre application
d'authentification : Malinois génère le code à chaque visite. La clé n'est plus jamais affichée ensuite.

## 3. Le test

Malinois se connecte **une seule fois**. En cas d'échec, il ne réessaie pas tout seul (deux échecs de
suite peuvent bloquer un compte) : corrigez, puis retestez. Les **réglages avancés** donnent accès à
tous les paramètres : voir [Connexion d'un site](Connexion-d-un-site).

## 4. Les statistiques

Pour un tracker connu, elles sont préréglées. Sinon, cliquez sur les valeurs de la page relevée :
voir [Statistiques d'un site](Statistiques-d-un-site).

## 5. Les alertes, puis la création

Ratio minimum, alerte si le site ne répond plus… puis **Ajouter le site** : il est relevé à chaque
collecte, et ses premières statistiques viennent du test.
