# Preuves EVE-NG — Lycée Horizon

Les fichiers de ce dossier proviennent de la maquette de laboratoire et ont été vérifiés/nettoyés avant publication. Ils ne signifient pas que tous les tests sont réussis : consulter la [matrice de validation](../tests/validation.md) et la [synthèse des résultats](../tests/results-eve-ng.md).

## Capture de topologie

- [`01-topologie-eve-ng.png`](01-topologie-eve-ng.png) — capture originale du canevas EVE-NG, publiée sans retouche. Elle remplace le diagramme logique comme illustration courante dans la documentation ; sa présence ne prouve pas à elle seule l’état de service ou la connectivité.

## Sorties et observations intégrées

| Fichier | Contenu / limite importante |
|---|---|
| [`02-etat-interfaces.txt`](02-etat-interfaces.txt) | Interfaces ; `R-LYCEE Ethernet0/0.999` est `deleted/down`, ce qui n’indique pas seul un défaut si ce VLAN est natif L2 sans passerelle. |
| [`03-vlans-ports.txt`](03-vlans-ports.txt) | Sortie corrigée : VLAN 10/20/30/40/99/999 présents sur les trois switches ; inclut STP `SW-EDU Et0/3` `Altn/BLK` sur les six VLAN. |
| [`04-trunks.txt`](04-trunks.txt) | Sortie trunk antérieure : elle annonce natif 999 et VLAN autorisés, mais l’ancienne liste active de `SW-EDU` n’affiche que 20/30. La refaire après le relevé corrigé 03. |
| [`05-adressage-clients.txt`](05-adressage-clients.txt) | Paramètres IP VPCS ; MAC et métadonnées locales supprimées. |
| [`06-passerelles.txt`](06-passerelles.txt) | Pings vers passerelles VLAN 10/20/30 uniquement. |
| [`07-meme-vlan.txt`](07-meme-vlan.txt) | Ping réussi entre deux hôtes du VLAN 30. |
| [`08-inter-vlan.txt`](08-inter-vlan.txt) | Flux VLAN 10 → VLAN 20 (enseignement) réussi 5/5 ; VLAN 30 → VLAN 10 refusé. Ajouter un ping VLAN 30 → VLAN 20. |
| [`09-dhcp-lan.txt`](09-dhcp-lan.txt) | Baux LAN ; Client-ID et adresses matérielles retirés. |
| [`10-dhcp-wan.txt`](10-dhcp-wan.txt) | Bail WAN `198.51.100.2/24` ; identifiants DHCP retirés. |
| [`11-route-defaut.txt`](11-route-defaut.txt) | Route `S*` via `198.51.100.1` ; route statique, pas route dynamique apprise. |
| [`12-nat-translations.txt`](12-nat-translations.txt) | Cinq traductions ICMP du client `10.10.30.51` vers `203.0.113.100`. |
| [`13-nat-statistics.txt`](13-nat-statistics.txt) | Compteurs avant/après trafic ; 20 hits, pic de 5 traductions après. |
| [`14-cible-externe.txt`](14-cible-externe.txt) | Ping 5/5 vers cible externe simulée `203.0.113.100`. |
| [`15-trafic-retour.txt`](15-trafic-retour.txt) | Note interprétative ; les réponses T12 et traductions T10 étayent le retour ICMP, sans capture indépendante. |
| [`16-acl-flux.txt`](16-acl-flux.txt) | Élèves → VLAN 10 refusé, élèves → VLAN 40 permis ; accès VLAN 20 requis mais pas encore vérifié par un essai direct. |
| [`17-extrait-running-config-R-LYCEE-nettoye.txt`](17-extrait-running-config-R-LYCEE-nettoye.txt) | Extrait expurgé de `show running-config`; ne prouve **pas** la sauvegarde persistante. |

## Sécurité et provenance

Le fichier source `show running-config` contenait des données d’authentification ; il n’est pas publié. L’extrait 17 est limité aux commandes utiles, sans mots de passe, secrets/hash, identifiants d’utilisateur ni domaine. Dans les sorties DHCP/VPCS, MAC, Client-ID et métadonnées non nécessaires ont été retirés. L’archive ZIP originale n’est pas incluse.

Avant toute nouvelle publication, retirer mots de passe, secrets/hash, comptes, clés privées, communautés SNMP, jetons, MAC/Client-ID et informations d’accès EVE-NG. Conserver échecs et états partiels. N’inclure aucun fichier `.unl`, image IOS/Cisco, licence ou disque virtuel.

## Compléments à recueillir

1. Un nouveau `show interfaces trunk` sur chaque switch après le relevé VLAN corrigé.
2. Un ping depuis Student-A (VLAN 30) vers Teacher-A (`10.10.20.51`, VLAN 20), qui doit rester accessible aux élèves.
3. Des essais supplémentaires VLAN 40/99 selon le besoin du lab.
4. Une preuve de sauvegarde persistante distincte de `show running-config`, expurgée avant publication.
