# Preuves EVE-NG — Lycée Horizon

Les fichiers de ce dossier proviennent de la maquette de laboratoire et ont été vérifiés/nettoyés avant publication. Ils ne signifient pas que tous les flux possibles sont testés : consulter la [matrice de validation](../tests/validation.md) et la [synthèse des résultats](../tests/results-eve-ng.md). Le scénario est fictif.

## Capture de topologie

- [`01-topologie-eve-ng.png`](01-topologie-eve-ng.png) — capture originale du canevas EVE-NG, publiée sans retouche. Elle remplace le diagramme logique comme illustration courante dans la documentation ; sa présence ne prouve pas à elle seule l’état de service ou la connectivité.

## Sorties et observations intégrées

| Fichier | Contenu / limite importante |
|---|---|
| [`02-etat-interfaces.txt`](02-etat-interfaces.txt) | État des interfaces ; `R-LYCEE Ethernet0/0.999` est maintenant `up/up`. Les interfaces routeur `Ethernet0/2` et `Ethernet0/3` indiquées administrativement arrêtées ne sont pas identifiées comme liens utilisés. |
| [`03-vlans-ports.txt`](03-vlans-ports.txt) | Sortie corrigée : VLAN 10/20/30/40/99/999 présents sur les trois switches ; inclut STP `SW-EDU Et0/3` `Altn/BLK` sur les six VLAN. |
| [`04-trunks.txt`](04-trunks.txt) | Relevé actualisé : VLAN 10/20/30/40/99/999 autorisés et actifs, natif 999. `SW-EDU Et0/3` n’a aucun VLAN en forwarding STP car le port est alternatif bloqué. |
| [`05-adressage-clients.txt`](05-adressage-clients.txt) | Paramètres IP VPCS ; MAC et métadonnées locales supprimées. |
| [`06-passerelles.txt`](06-passerelles.txt) | Pings vers passerelles VLAN 10/20/30 uniquement. |
| [`07-meme-vlan.txt`](07-meme-vlan.txt) | Ping réussi entre deux hôtes du VLAN 30. |
| [`08-inter-vlan.txt`](08-inter-vlan.txt) | Flux VLAN 10 → VLAN 20 réussi 5/5 ; VLAN 30 → VLAN 10 refusé. |
| [`09-dhcp-lan.txt`](09-dhcp-lan.txt) | Baux LAN ; Client-ID et adresses matérielles retirés. |
| [`10-dhcp-wan.txt`](10-dhcp-wan.txt) | Bail WAN `198.51.100.2/24` ; identifiants DHCP retirés. |
| [`11-route-defaut.txt`](11-route-defaut.txt) | Route `S*` via `198.51.100.1` ; route statique, pas route dynamique apprise. |
| [`12-nat-translations.txt`](12-nat-translations.txt) | Cinq traductions ICMP du client `10.10.30.51` vers `203.0.113.100`. Ces lignes ne sont pas une capture immédiate du nouveau ping de la preuve 16. |
| [`13-nat-statistics.txt`](13-nat-statistics.txt) | Compteurs avant/après trafic ; 20 hits, pic de 5 traductions après. |
| [`14-cible-externe.txt`](14-cible-externe.txt) | Ping 5/5 vers la cible externe simulée `203.0.113.100`. |
| [`15-trafic-retour.txt`](15-trafic-retour.txt) | Note interprétative ; la preuve de retour ICMP est maintenant visible directement dans le ping Student-A → `203.0.113.100` du fichier 16. |
| [`16-acl-flux.txt`](16-acl-flux.txt) | VLAN 30 → VLAN 10 refusé ; VLAN 20 (enseignant), VLAN 40 (serveur) et cible externe répondent 5/5. Compteurs ACL inclus ; la règle finale `permit ... any` reste plus large que ces seuls flux. |
| [`17-extrait-startup-config-R-LYCEE-nettoye.txt`](17-extrait-startup-config-R-LYCEE-nettoye.txt) | Extrait expurgé d’une sortie `show startup-config` ; atteste la configuration enregistrée du routeur, sans être un export complet ni prouver la sauvegarde du fichier EVE-NG. |

## Sécurité et provenance

L’archive ZIP originale n’est pas publiée. La source startup-config contenait des données d’authentification ; seuls les éléments réseau nécessaires figurent dans l’extrait 17. Comptes, mots de passe, secrets/hash, domaine, clés et commandes d’authentification ont été omis. Dans les sorties DHCP/VPCS, MAC, Client-ID et métadonnées non nécessaires ont été retirés.

Avant toute nouvelle publication, retirer mots de passe, secrets/hash, comptes, clés privées, communautés SNMP, jetons, MAC/Client-ID et informations d’accès EVE-NG. Conserver les échecs et états partiels. N’inclure aucun fichier `.unl`, image IOS/Cisco, licence ou disque virtuel.

## Compléments facultatifs ou ciblés

1. Pour associer sans ambiguïté une table PAT au même essai que le ping retour : depuis Student-A, `ping 203.0.113.100`, puis immédiatement sur `R-LYCEE`, `show ip nat translations`. `show ip nat statistics` est facultatif.
2. Un ping direct vers VLAN 99 peut compléter la couverture de bout en bout si ce flux fait partie des exigences.
3. Les services HTTP et DNS ne sont pas des objectifs du projet ; aucune preuve de test de ces services n’est attendue.
