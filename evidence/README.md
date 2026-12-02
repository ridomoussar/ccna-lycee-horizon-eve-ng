# Preuves EVE-NG — Lycée Horizon

Les fichiers de ce dossier proviennent de l’archive fournie pour le lab, puis ont été vérifiés et nettoyés avant intégration. Ils ne signifient pas que tous les tests sont réussis : consulter la [matrice de validation](../tests/validation.md) et la [synthèse des résultats](../tests/results-eve-ng.md), qui distinguent réussite, résultat partiel, anomalie et absence de preuve.

## Capture de topologie

- [`01-topologie-eve-ng.png`](01-topologie-eve-ng.png) — capture du canevas EVE-NG fourni. Elle montre les noms, liaisons et principaux sous-réseaux de la maquette. La présence d’un nœud dans le canevas ne prouve pas à elle seule son état de service ou sa connectivité.

## Sorties et observations intégrées

| Fichier | Contenu / limite importante |
|---|---|
| [`02-etat-interfaces.txt`](02-etat-interfaces.txt) | Interfaces ; `R-LYCEE Ethernet0/0.999` est `deleted/down`. |
| [`03-vlans-ports.txt`](03-vlans-ports.txt) | Inventaires VLAN ; VLAN 40/99/999 absents de la sortie `SW-EDU`. |
| [`04-trunks.txt`](04-trunks.txt) | Trunks, VLAN autorisés/natifs et forwarding STP ; aucun VLAN en forwarding sur `SW-EDU Et0/3`. |
| [`05-adressage-clients.txt`](05-adressage-clients.txt) | Paramètres IP VPCS ; MAC et métadonnées locales supprimées. |
| [`06-passerelles.txt`](06-passerelles.txt) | Pings vers passerelles VLAN 10/20/30 uniquement. |
| [`07-meme-vlan.txt`](07-meme-vlan.txt) | Ping réussi entre deux hôtes du VLAN 30. |
| [`08-inter-vlan.txt`](08-inter-vlan.txt) | Flux Administration → Personnel réussi ; Élèves → Administration refusé. |
| [`09-dhcp-lan.txt`](09-dhcp-lan.txt) | Baux LAN ; Client-ID et adresses matérielles retirés. |
| [`10-dhcp-wan.txt`](10-dhcp-wan.txt) | Bail WAN `198.51.100.2/24` ; identifiants DHCP retirés. |
| [`11-route-defaut.txt`](11-route-defaut.txt) | Route `S*` via `198.51.100.1` ; route statique, pas route dynamique apprise. |
| [`12-nat-translations.txt`](12-nat-translations.txt) | Cinq traductions ICMP du client `10.10.30.51` vers `203.0.113.100`. |
| [`13-nat-statistics.txt`](13-nat-statistics.txt) | Compteurs avant/après trafic ; 20 hits, pic de 5 translations après. |
| [`14-cible-externe.txt`](14-cible-externe.txt) | Ping 5/5 vers cible externe simulée `203.0.113.100`. |
| [`15-trafic-retour.txt`](15-trafic-retour.txt) | Note interprétative ; les réponses T12 et traductions T10 étayent le retour ICMP, sans capture indépendante. |
| [`16-acl-flux.txt`](16-acl-flux.txt) | ACL et essais vers VLAN 10/40 ; aucun essai vers VLAN 20, la règle `permit ... any` peut l’autoriser. |
| [`17-extrait-running-config-R-LYCEE-nettoye.txt`](17-extrait-running-config-R-LYCEE-nettoye.txt) | Extrait expurgé de `show running-config`; ne prouve **pas** la sauvegarde persistante. |

## Sécurité et provenance

Le fichier source `show running-config` contenait des données d’authentification ; il n’est pas publié. L’extrait 17 a été limité aux commandes de réseau nécessaires, sans mots de passe, secrets/hash, identifiants d’utilisateur ni domaine. Dans les fichiers DHCP et VPCS, les MAC, Client-ID et métadonnées non nécessaires ont été retirés. L’archive ZIP originale n’est pas incluse.

Avant d’ajouter de nouvelles preuves : retirer les mots de passe, secrets et hashes, noms d’utilisateur, clés privées, communautés SNMP, jetons, identifiants DHCP/MAC et informations d’accès EVE-NG. Garder les échecs et résultats partiels ; ne pas les remplacer par le résultat attendu. N’inclure aucun fichier `.unl`, image IOS/Cisco, licence ou machine virtuelle.

## Compléments à recueillir dans EVE-NG

1. Un relevé détaillé `show spanning-tree` pour `SW-EDU Et0/3` et la raison de son absence de forwarding.
2. La liste des VLAN/SVI sur `SW-EDU`, dont VLAN 40, 99 et 999 si le design le requiert.
3. Un essai Élèves → Personnel (VLAN 20), puis un contrôle/correctif de l’ACL.
4. Des essais supplémentaires pour les VLAN 40/99 si requis.
5. Une preuve de sauvegarde persistante distincte de `show running-config`, nettoyée avant publication.
