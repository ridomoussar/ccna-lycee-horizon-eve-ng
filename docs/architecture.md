# Architecture — Lycée Horizon

## Contexte et périmètre

Lycée Horizon est un **scénario pédagogique fictif** de réseau de campus réparti entre un bâtiment administratif et un bâtiment pédagogique. Cette documentation distingue les éléments visibles dans la capture EVE-NG et les sorties CLI/VPCS des intentions qui ne sont pas encore validées. La maquette n’est pas une infrastructure réelle ni une configuration prête pour la production.

## Topologie observée

![Topologie du lab Lycée Horizon](../images/topologie-lycee-horizon.png)

La [capture EVE-NG d’origine](../evidence/01-topologie-eve-ng.png) fait foi pour la disposition graphique. Les libellés de ports sont ceux lisibles sur l’image ; les sorties CLI attestent l’état des interfaces/trunks mais ne prouvent pas seules chaque correspondance de câble.

| Nœud | Rôle observé |
|---|---|
| `R-LYCEE` | Routage inter-VLAN par sous-interfaces, DHCP LAN, client DHCP WAN, NAT/PAT, filtrage des étudiants |
| `R-ISP` | Réseau WAN de lab, serveur DHCP du WAN et route vers le réseau externe simulé |
| `SW-CORE` | Commutateur central reliant routeur, accès bâtiments et serveur interne |
| `SW-ADM` | Commutateur d’accès du bâtiment administratif |
| `SW-EDU` | Commutateur d’accès du bâtiment pédagogique |
| `SVR-EDU` | Serveur interne VLAN 40, `10.10.40.10/24` |
| Remote server | Cible ICMP du réseau externe de lab, `203.0.113.100` |

Les liaisons de la capture sont `R-LYCEE Ethernet0/0`–`SW-CORE Et0/0`, `R-LYCEE Ethernet0/1`–`R-ISP Ethernet0/0`, `SW-CORE Et0/1`–`SW-ADM Et0/0`, `SW-CORE Et0/2`–`SW-EDU Et0/0`, `SW-ADM Et0/3`–`SW-EDU Et0/3`, et `SVR-EDU`–`SW-CORE Et0/3`. Les postes illustrés sont rattachés aux ports d’accès des switches de bâtiment. Vérifier les ports dans le lab avant de recopier cette représentation lors d’un autre déploiement.

## Segmentation et adressage vus dans les sorties

| Segment | Fonction | Réseau | Passerelle / adresse observée |
|---|---|---|---|
| VLAN 10 | ADMIN | `10.10.10.0/24` | `R-LYCEE 10.10.10.1` |
| VLAN 20 | STAFF | `10.10.20.0/24` | `R-LYCEE 10.10.20.1` |
| VLAN 30 | STUDENTS | `10.10.30.0/23` | `R-LYCEE 10.10.30.1` |
| VLAN 40 | SERVERS | `10.10.40.0/24` | `R-LYCEE 10.10.40.1`; serveur `.10` |
| VLAN 99 | MANAGEMENT | `10.10.99.0/24` | `R-LYCEE 10.10.99.1`; switches `.2`, `.3`, `.4` |
| VLAN 999 | Native | sans IP | visible sur `SW-CORE` et `SW-ADM`, absent de `show vlan brief` sur `SW-EDU` |
| WAN lab | `R-LYCEE` ↔ `R-ISP` | `198.51.100.0/24` | WAN `R-LYCEE .2` par DHCP ; `R-ISP .1` |
| Externe simulé | `R-ISP` ↔ serveur | `203.0.113.0/24` | `R-ISP .1` ; serveur `.100` |

Les préfixes `198.51.100.0/24` et `203.0.113.0/24` sont des plages TEST-NET réservées à la documentation ; le ping observé cible un serveur dans le lab, pas une adresse Internet publique réelle.

## Rôles et chemins de trafic

1. Les postes observés des VLAN 10, 20 et 30 reçoivent des paramètres DHCP de `R-LYCEE` et utilisent leur passerelle de sous-interface.
2. Les trunks 802.1Q relient les équipements de commutation et `R-LYCEE`. Le natif configuré/annoncé est VLAN 999 ; il faut résoudre l’absence de ce VLAN dans l’inventaire de `SW-EDU`.
3. Pour les flux inter-VLAN testés, `R-LYCEE` assure le routage. Administration → Personnel fonctionne ; Élèves → Administration est bloqué par `STUDENTS-IN`.
4. Pour la cible externe de lab, `R-LYCEE` sort vers `R-ISP`, traduit l’adresse source avec PAT vers `198.51.100.2`, puis `R-ISP` route vers `203.0.113.100`. Les cinq réponses ICMP et les traductions correspondantes sont observées.

## État des services et sécurité

- **DHCP LAN :** des bindings et clients confirment des baux VLAN 10/20/30 depuis `R-LYCEE`. Les VLAN 40/99 ne sont pas couverts par ces preuves.
- **DHCP WAN :** `R-LYCEE Ethernet0/1` a reçu `198.51.100.2/24` de `R-ISP` (`198.51.100.1`), bail 86400 s.
- **Route par défaut :** `S*` via `198.51.100.1`. L’extrait `running-config` montre une route statique avec l’option `dhcp`; ne pas la décrire comme un apprentissage dynamique.
- **NAT/PAT :** cinq traductions ICMP sont visibles pour un ping depuis `10.10.30.51` vers `203.0.113.100`. Statistiques post-trafic : 20 hits, 0 miss et pic de cinq traductions.
- **ACL étudiants :** les flux élèves → VLAN 10 (refusé) et élèves → VLAN 40 (autorisé) ont été testés. La règle finale `permit ... any` peut autoriser le VLAN 20 ; ce flux n’a pas été testé et l’objectif de séparation n’est pas prouvé.
- **STP :** `SW-EDU Et0/3` apparaît comme trunk mais aucun VLAN n’y est en forwarding. Déterminer avec `show spanning-tree` si c’est un blocage attendu ou une anomalie.
- **Sauvegarde :** seule une running-config nettoyée partielle est publiée ; la sauvegarde persistante n’est pas prouvée.

La matrice de résultats détaillée est dans [`../tests/validation.md`](../tests/validation.md), et la synthèse dans [`../tests/results-eve-ng.md`](../tests/results-eve-ng.md).

## Limites techniques

Les sorties correspondent aux images IOS utilisées dans la maquette fournie ; d’autres versions peuvent présenter des interfaces ou commandes différentes. Les modèles du dépôt sont des exemples nettoyés et non des exports complets. Ne publier aucune image propriétaire, licence, secret ou configuration non expurgée.
