# Rapport de troubleshooting DNS

- **Auteur :** Gregory Kabasele
- **Date :** 27/11/2026
- **Exercice :** Situation 1
- **Usage IA :** Claude Opus 5.5 (effort moyen), utilisé comme aide à la résolution, ainsi que pour la rédaction, la reformulation et la mise en page Markdown. Les manipulations, tests et captures ont été réalisés par moi-même. Voir le compte-rendu en fin de rapport.

# 1. Bug Report

Le directeur se plaint de ne plus pouvoir accéder à Internet ni aux services de l'entreprise.

L'infrastructure est simulée dans GNS3 2.2.49, dans la VM fournie. Le DNS est assuré par BIND 9.18 sur deux serveurs : le `resolver` (192.168.0.2) et le `soa` (192.168.0.3). Le serveur `dhcp` (192.168.0.1) tourne sous ISC DHCP. Les clients sont configurés en DHCP.

<img alt="topologie" src="https://github.com/user-attachments/assets/9d680f9d-ac3c-4b3d-885e-0210fa1656c4" />

Pour reproduire le bug :

1. Démarrer tous les nœuds dans GNS3.
2. Sur le serveur DHCP, lancer `dhcpd -d` dans `/etc/dhcp/`.
3. Sur le resolver et sur le soa, lancer `named -g` dans `/etc/bind/`.
4. Depuis le poste `direction`, faire un `ping www.google.com` et un `ping www.woodytoys.lab`.

Les deux pings échouent avec le message `Temporary failure in name resolution`.

# 2. Collecte des symptômes

## Vérification de la connectivité avec la commande `ping`

Dans un premier temps, je vérifie la configuration DNS reçue par le client, puis sa connectivité vers Internet, depuis le poste `direction`.

```bash
cat /etc/resolv.conf
ping -c 3 8.8.8.8
```

<img alt="ping-direction" src="https://github.com/user-attachments/assets/20f3b296-84c7-4437-82d1-e4e4b5d0924e" />

Le client utilise bien le resolver (`192.168.0.2`) comme serveur DNS, et le ping vers `8.8.8.8` passe sans perte. Je peux donc écarter un problème de DHCP ou de connectivité réseau.

Seule la résolution de noms échoue. Je passe ensuite à la vérification des serveurs DNS.

## Vérification des ports d'écoute avec `netstat`

Je vérifie que les deux serveurs DNS sont bien à l'écoute sur le port 53. La console des serveurs utilise BusyBox, dont le `netstat` ne supporte pas l'option `-p`. J'utilise donc :

```bash
netstat -tuln | grep :53
```

Sur le resolver :

<img alt="netstat-resolver" src="https://github.com/user-attachments/assets/0ec39579-7472-4fa6-8c38-93ead47d0c86" />

Sur le soa :

<img alt="netstat-soa" src="https://github.com/user-attachments/assets/197a1c98-8d57-4497-89ab-a795a2bd252d" />

Les deux serveurs écoutent sur le port 53, en TCP et en UDP, sur leur adresse IP (`192.168.0.2` et `192.168.0.3`). La couche transport fonctionne : le problème est donc applicatif.

## Analyse des réponses DNS avec `dig`

J'interroge ensuite directement chaque serveur DNS depuis `direction`, pour savoir lequel pose problème.

```bash
dig @192.168.0.3 www.woodytoys.lab
```

<img alt="dig-soa" src="https://github.com/user-attachments/assets/6be1c9fa-3724-4060-8437-655a9a143ac1" />

Le SOA répond correctement : `status: NOERROR`, et `www.woodytoys.lab` correspond à `192.168.0.4`. Il fonctionne donc normalement.

```bash
dig @192.168.0.2 www.google.com
```

<img alt="dig-resolver-google" src="https://github.com/user-attachments/assets/a0736b89-c5ef-4e3e-927c-1187d13bfda6" />

Le resolver, lui, répond `status: REFUSED` avec `EDE: 18 (Prohibited)` et `recursion requested but not available`. J'obtiens le même résultat pour `www.woodytoys.lab`.

Cette erreur indique que le resolver reçoit bien la requête, mais qu'il refuse de la traiter : une règle d'accès lui interdit de faire la récursion pour ce client.

## Analyse des échanges DNS avec Wireshark

Pour le confirmer, je lance une capture sur le lien entre `direction` et le switch (filtre `dns`), pendant un `dig @192.168.0.2 www.google.com`.

<img alt="wireshark-refused" src="https://github.com/user-attachments/assets/9a665f9a-25c1-4244-9e9a-1abd15c7cb33" />

La requête arrive bien au resolver, qui répond immédiatement avec `Recursion available: 0` et `Reply code: Refused (5)`. Aucune autre trame DNS n'apparaît : le resolver ne tente même pas de contacter un autre serveur, il bloque directement la requête.

## Analyse des logs

Je regarde enfin les logs de BIND, affichés grâce à l'option `named -g`.

<img alt="log-resolver" src="https://github.com/user-attachments/assets/119cd40e-dbd7-46ab-b5f7-33b4209428db" />

Le resolver démarre sans erreur (`all zones loaded`, `running`). Le soa charge aussi ses zones correctement (`zone woodytoys.lab/IN: loaded serial 2024111501`). Les erreurs IPv6 et DNSSEC (`broken trust chain`) présentes dans son log sont sans rapport avec le problème, puisqu'il répond normalement pour sa zone.

Les services tournent donc normalement : le problème vient d'une règle de configuration, et non d'un plantage.

# 3. Identification et description du problème

Récapitulatif des indices :

- Le réseau et la couche transport fonctionnent.
- Le SOA répond correctement pour sa zone.
- Le resolver refuse volontairement la récursion au client (`REFUSED`, `Prohibited`).

Mon hypothèse est que le réseau des clients (`192.168.0.0/24`) n'est pas autorisé dans la directive `allow-recursion` du resolver.

Afin de la confirmer, j'inspecte le fichier de configuration du resolver :

```bash
cat /etc/bind/named.conf
```

<img alt="named-conf-avant" src="https://github.com/user-attachments/assets/4f8d1ed2-1b34-4685-82b6-6b49cd278a2d" />

La récursion n'est autorisée que pour `192.168.1.0/24`, un réseau qui n'existe pas dans cette infrastructure, au lieu de `192.168.0.0/24`. L'hypothèse est confirmée.

# 4. Proposition de solution

Je remplace `192.168.1.0/24` par `192.168.0.0/24` dans la directive `allow-recursion` :

<img alt="named-conf-apres" src="https://github.com/user-attachments/assets/7cb8a690-8eb8-4962-b68a-fcedeba6a73b" />

Après avoir redémarré BIND (`named -g`), je retente les pings depuis `direction` :

```bash
ping -c 3 www.google.com
ping -c 3 www.woodytoys.lab
```

<img alt="ping-apres" src="https://github.com/user-attachments/assets/96a0862f-2322-40c9-b375-6ae44e105e91" />

Les deux noms sont maintenant résolus et les pings passent. Le problème a donc l'air d'être corrigé.

