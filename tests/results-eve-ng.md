# Résultats observés dans EVE-NG — Lycée Horizon

## Périmètre et méthode

Cette synthèse transcrit l’archive fournie par l’auteur : une capture du canevas EVE-NG et des sorties CLI/VPCS. Le scénario est un **lab fictif**. Les plages `198.51.100.0/24` et `203.0.113.0/24` sont des adresses de documentation (TEST-NET), pas des adresses Internet réelles. Les données d’authentification, identifiants client DHCP et adresses MAC présents dans certains fichiers sources ont été retirés avant publication.

Les preuves ne comportent pas un horodatage de test cohérent pour toutes les commandes. Les heures d’expiration DHCP sont recopiées comme affichées par l’IOS, sans fuseau précisé ; elles ne sont pas utilisées ici pour dater l’ensemble de la campagne.

## Topologie et adressage constatés

La capture montre `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, le serveur interne `SVR-EDU` (`10.10.40.10/24`) et un serveur externe simulé (`203.0.113.100`). Les interfaces WAN vues dans les sorties sont `R-LYCEE Ethernet0/1` (`198.51.100.2/24`) et `R-ISP Ethernet0/0` (`198.51.100.1/24`). Le côté externe de `R-ISP` est `203.0.113.1`.

Les sous-interfaces du routeur montrent les passerelles 10.10.10.1/24 (VLAN 10), 10.10.20.1/24 (VLAN 20), 10.10.30.1/23 (VLAN 30), 10.10.40.1/24 (VLAN 40) et 10.10.99.1/24 (VLAN 99). L’interface VLAN de gestion des commutateurs est affichée comme `10.10.99.2`, `.3` et `.4` sur `SW-CORE`, `SW-ADM` et `SW-EDU`.

## Résultats réussis (dans le périmètre testé)

- **T04 — passerelles :** cinq réponses ICMP depuis des clients des VLAN 10, 20 et 30 vers leurs passerelles respectives.
- **T05 — même VLAN :** Student-A (`10.10.30.51`) reçoit cinq réponses de `10.10.30.50` dans le VLAN 30.
- **T07 — DHCP LAN :** baux visibles sur `R-LYCEE` pour les sous-réseaux VLAN 10, 20 et 30 ; sorties de clients confirment adresse, masque, passerelle et serveur DHCP pour ces VLAN. Aucun client VLAN 40/99 n’est prouvé.
- **T08 — DHCP WAN :** bail reçu de `R-ISP` : `198.51.100.2/24`, routeur/serveur DHCP `198.51.100.1`, état `Bound`, durée du bail 86400 secondes.
- **T09 — route par défaut :** `S* 0.0.0.0/0` via `198.51.100.1`, interface `Ethernet0/1`. Attention : le code `S*` identifie une route statique. L’extrait de configuration montre `ip route 0.0.0.0 0.0.0.0 Ethernet0/1 dhcp`; ce n’est pas la preuve d’une route dynamique apprise du bail.
- **T10/T11 — NAT/PAT :** cinq traductions ICMP de `10.10.30.51` à `198.51.100.2` vers `203.0.113.100`. Les statistiques passent de 0 hit à 20 hits (0 miss), avec un pic de cinq traductions ; 10 traductions expirées apparaissent dans le relevé après trafic.
- **T12 — cible externe :** cinq réponses ICMP de `203.0.113.100` sont reçues par Student-A. Cela valide le ping vers la cible de lab, pas un accès Internet général.

## Résultats partiels / anomalies

- **T01 — interfaces :** les interfaces utiles des routeurs et commutateurs sont généralement actives ; toutefois, `R-LYCEE Ethernet0/0.999` est `deleted/down`. Des interfaces non utilisées sont administrativement arrêtées. Les sorties ne démontrent pas chaque liaison de bout en bout.
- **T02 — VLAN :** `SW-CORE` et `SW-ADM` listent les VLAN attendus, dont 999. Sur `SW-EDU`, `show vlan brief` ne liste que les VLAN 1, 20 et 30 (hors VLAN par défaut hérités) : VLAN 40, 99 et 999 y sont absents. À rapprocher du SVI `Vlan99` affiché `up/up` et à diagnostiquer.
- **T03/T16 — trunk et STP :** les ports trunk affichés utilisent le VLAN natif 999 et autorisent 10,20,30,40,99,999. Sur `SW-EDU`, seuls 20/30 sont actifs sur les trunks ; `Et0/3` n’a aucun VLAN en forwarding STP. Impossible, sur ces seules sorties, de conclure si c’est un blocage redondant intentionnel ou une anomalie de câblage/STP.
- **T06 — inter-VLAN :** Administration → Personnel fonctionne (5/5) et Élèves → Administration est bloqué (5 réponses ICMP « administratively prohibited »). Seuls ces deux flux sont testés ; ne pas généraliser à toutes les communications inter-VLAN.
- **T13 — retour :** les réponses au ping T12 et les traductions T10 étayent le trafic retour ICMP. Le fichier original intitulé « trafic retour » est une note interprétative, pas une sortie indépendante ni une capture de paquets.
- **T14 — ACL :** l’ACL `STUDENTS-IN` est appliquée en entrée sur la sous-interface VLAN 30 dans l’extrait fourni. Le flux élèves → VLAN 10 est refusé, et élèves → serveur VLAN 40 (`10.10.40.10`) est autorisé. Il n’y a pas de test vers le VLAN 20 ; la règle finale `permit ip 10.10.30.0 0.0.1.255 any` peut l’autoriser. L’isolation des élèves n’est donc pas démontrée et la règle mérite une revue.

## Non prouvé

- **T15 — persistance de configuration :** le fichier source dit « configuration sauvegardée », mais son contenu est une sortie `show running-config` avec des données d’authentification (expurgées dans le dépôt). Une running-config seule ne prouve ni `startup-config` ni la sauvegarde du lab EVE-NG. Il faut recueillir une preuve distincte.
- Les flux vers/depuis VLAN 99, les accès aux serveurs selon le besoin, les tests étudiants vers VLAN 20, ainsi que les autres combinaisons inter-VLAN ne sont pas établis par l’archive.
- Aucun service applicatif (DNS, HTTP, SSH, etc.) n’est testé : les preuves de connectivité sont ICMP.

## Références des preuves

La capture est dans [`../evidence/01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). Les observations détaillées et leur statut sont dans la [matrice T01–T16](validation.md). La configuration publique est limitée à un [extrait nettoyé de running-config](../evidence/17-extrait-running-config-R-LYCEE-nettoye.txt) et ne doit pas être traitée comme export complet ou preuve de sauvegarde.
