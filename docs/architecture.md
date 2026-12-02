# Architecture — Lycée Horizon

## Contexte et périmètre

Lycée Horizon est un **scénario pédagogique fictif** de réseau de campus réparti entre un bâtiment administratif et un bâtiment pédagogique. Cette documentation distingue les éléments visibles dans EVE-NG et les sorties CLI/VPCS des intentions qui ne sont pas encore validées. La maquette n’est pas une infrastructure réelle ni une configuration de production.

## Topologie observée

![Capture originale de la topologie EVE-NG, affichée sans retouche](../evidence/01-topologie-eve-ng.png)

L’illustration logique précédente a été remplacée par la capture originale fournie, conservée telle quelle. La source Mermaid historique est archivée dans [`../images/topologie-logique-archivee.mmd`](../images/topologie-logique-archivee.mmd) ; elle n’est pas utilisée pour produire l’image actuellement affichée. Les libellés de ports de la capture sont ceux du canevas ; ils ne constituent pas une vérification indépendante de chaque câble.

| Nœud | Rôle observé |
|---|---|
| `R-LYCEE` | Routage inter-VLAN, DHCP LAN, client DHCP WAN, NAT/PAT, ACL étudiants |
| `R-ISP` | Réseau WAN de laboratoire, DHCP WAN et routage externe simulé |
| `SW-CORE` | Commutateur central reliant routeur, accès bâtiments et serveur interne |
| `SW-ADM` | Commutateur d’accès du bâtiment administratif |
| `SW-EDU` | Commutateur d’accès du bâtiment pédagogique |
| `SVR-EDU` | Serveur VLAN 40, `10.10.40.10/24` |
| Remote server | Cible ICMP du réseau de test, `203.0.113.100` |

## Segmentation et adressage observés

| Segment | Fonction | Réseau | Passerelle / adresse observée |
|---|---|---|---|
| VLAN 10 | ADMIN | `10.10.10.0/24` | `R-LYCEE 10.10.10.1` |
| VLAN 20 | STAFF / enseignement | `10.10.20.0/24` | `R-LYCEE 10.10.20.1` |
| VLAN 30 | STUDENTS | `10.10.30.0/23` | `R-LYCEE 10.10.30.1` |
| VLAN 40 | SERVERS | `10.10.40.0/24` | `R-LYCEE 10.10.40.1`; serveur `.10` |
| VLAN 99 | MANAGEMENT | `10.10.99.0/24` | `R-LYCEE 10.10.99.1`; switches `.2`, `.3`, `.4` |
| VLAN 999 | NATIVE | sans IP de passerelle montrée | Listé sur `SW-CORE`, `SW-ADM` et `SW-EDU` dans la sortie corrigée |
| WAN de lab | `R-LYCEE` ↔ `R-ISP` | `198.51.100.0/24` | Bail `R-LYCEE .2`; `R-ISP .1` |
| Externe simulé | `R-ISP` ↔ serveur | `203.0.113.0/24` | `R-ISP .1`; serveur `.100` |

Les plages `198.51.100.0/24` et `203.0.113.0/24` sont réservées à la documentation. Le test vise un serveur simulé dans le lab, pas Internet.

## Commutation, trunks et STP

La sortie corrigée de `show vlan brief` confirme VLAN 10/20/30/40/99/999 sur les trois commutateurs. Sur `SW-EDU`, `Et0/1` est associé au VLAN 20 et `Et0/2` ainsi que `Et1/0` au VLAN 30.

La topologie forme un triangle de commutation : `SW-CORE` est relié à `SW-ADM` et `SW-EDU`, et un lien relie aussi `SW-ADM` à `SW-EDU`. Sur ce dernier, `show spanning-tree int e0/3` affiche le rôle `Altn` et l’état `BLK` pour VLAN 10/20/30/40/99/999. Ce blocage du chemin alternatif est cohérent avec la prévention des boucles STP et ne doit pas être présenté comme une panne. La preuve `04-trunks.txt` provient d’un état où seuls 20/30 étaient listés actifs sur `SW-EDU`; un nouveau `show interfaces trunk` reste à recueillir pour confirmer l’état opérationnel après la correction VLAN.

## Chemins de trafic et validation

1. Les clients observés des VLAN 10, 20 et 30 obtiennent des paramètres DHCP de `R-LYCEE` et utilisent leur passerelle.
2. `R-LYCEE` assure le routage inter-VLAN. Le flux VLAN 10 → VLAN 20 (administration → enseignant) répond 5/5 ; VLAN 30 → VLAN 10 est refusé par l’ACL.
3. Les élèves doivent aussi pouvoir joindre les enseignants du VLAN 20. La configuration avec `permit ... any` l’autorise théoriquement, mais un test direct VLAN 30 → VLAN 20 manque. Il faut conserver cet accès dans toute politique ACL.
4. Vers la cible de lab `203.0.113.100`, cinq réponses ICMP et les traductions PAT vers `198.51.100.2` sont observées.

## Services et sécurité

- **DHCP LAN :** baux et paramètres clients sont observés dans les VLAN 10/20/30 ; les VLAN 40/99 ne sont pas couverts par ces preuves.
- **DHCP WAN :** `R-LYCEE Ethernet0/1` obtient `198.51.100.2/24` de `R-ISP` (`198.51.100.1`), bail 86400 s.
- **Route par défaut :** `S*` via `198.51.100.1` ; la route est statique, pas une route apprise dynamiquement.
- **NAT/PAT :** cinq traductions ICMP sont visibles pour `10.10.30.51` vers `203.0.113.100` ; statistiques post-trafic : 20 hits, 0 miss, pic de cinq traductions.
- **ACL étudiants :** VLAN 30 → VLAN 10 est refusé et VLAN 30 → serveur VLAN 40 est autorisé dans les essais. VLAN 30 → enseignants VLAN 20 doit rester permis et être testé directement. La règle finale `permit ... any` va au-delà de ce besoin ; toute restriction doit expliciter les destinations nécessaires sans couper l’accès enseignants.
- **Sauvegarde :** seule une running-config nettoyée partielle est publiée ; la sauvegarde persistante n’est pas prouvée.

Voir la [matrice de validation](../tests/validation.md) et la [synthèse des résultats](../tests/results-eve-ng.md).
