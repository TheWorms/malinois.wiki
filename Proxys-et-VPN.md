**Configuration › Connexions › Proxys et VPN.** Chaque site peut passer par un proxy ou un VPN plutôt
que de partir directement de Malinois. La règle est toujours la même : **un site rattaché à un proxy
n'est jamais visité en direct**. Si le proxy ne répond pas, ou s'il est désactivé, la visite est annulée.

![Proxys et VPN](images/proxys-vpn.png)

## Proxys

HTTP, HTTPS ou SOCKS5, avec ou sans identifiant. « Essayer » demande l'IP de sortie à un service d'écho
public, à travers le proxy. Ensuite, dans la fiche de chaque site : **Connexion réseau** → ce proxy.

À savoir : le navigateur invisible et le solveur Cloudflare ne savent pas s'identifier auprès d'un proxy
SOCKS. Un site qui en a besoin, derrière un SOCKS avec identifiant, voit sa visite annulée avec la raison :
choisissez alors un proxy HTTP.

## VPN (gluetun)

Malinois n'embarque pas de client VPN : il passe par le proxy HTTP d'un conteneur
[gluetun](https://github.com/qdm12/gluetun). Ce conteneur peut tourner sur la même machine que Malinois
(dans le même `docker-compose.yml`, l'adresse du proxy est alors le nom du service, par exemple
`vpn-protonvpn`) ou sur une autre machine du réseau. Tous les fournisseurs gérés par gluetun sont
proposés.

1. Dépliez **Mettre en place un VPN**, choisissez votre fournisseur : le `docker-compose.yml` est écrit
   pour lui, avec un lien vers sa page dans la documentation de gluetun.

   ![Guide VPN](images/guide-vpn.png)

2. Remplacez les valeurs entre `< >`, puis `docker compose up -d`.
3. Dans Malinois, ajoutez-le avec le genre **VPN** et ce fournisseur : adresse de la machine, port
   `8888`, identifiant et mot de passe du proxy de gluetun, et (facultatif) son serveur de contrôle
   `http://<machine>:8000`.
4. **Vérifier le VPN** lit son état et l'IP publique auprès de gluetun. Les versions récentes de gluetun
   peuvent protéger ce serveur par une clé : renseignez-la dans le formulaire.
5. Rattachez les sites concernés à ce VPN, dans leur fiche.

Plusieurs VPN (fournisseurs ou pays différents) : un conteneur chacun, sur d'autres ports.

## Activer, désactiver

Chaque proxy et chaque VPN a un interrupteur. Désactivé, les sites qui passent par lui ne sont pas
visités (jamais en direct) ; les listes de choix l'indiquent.

## Bloquer les connexions sans proxy

Option, désactivée par défaut. Activée, aucun site n'est plus visité en direct : la collecte annule la
visite d'un site sans proxy, et l'assistant refuse de tester un site sans en choisir un.
