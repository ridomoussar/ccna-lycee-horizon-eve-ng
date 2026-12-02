# Décisions et état du lab

Ce document différencie le scénario de conception, les éléments observés dans EVE-NG et les points qui restent à confirmer. Le projet représente un lab fictif ; il ne décrit pas un réseau réel d’établissement.

## Décisions et observations

| Sujet | Observation issue des éléments fournis | État / suite |
|---|---|---|
| Équipements | `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, `SVR-EDU`, serveur externe simulé | Noms confirmés par capture et sorties |
| Segmentation | VLAN 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 SERVERS, 99 MANAGEMENT, 999 NATIVE | `SW-EDU` ne liste que VLAN 1/20/30 dans `show vlan brief`; VLAN 40/99/999 à vérifier |
| Routage inter-VLAN | Sous-interfaces 802.1Q sur `R-LYCEE` | Passerelles VLAN 10/20/30 répondent ; deux flux inter-VLAN testés seulement |
| DHCP LAN | Pools sur `R-LYCEE` pour VLAN 10/20/30 | Baux et clients observés ; VLAN 40/99 non démontrés |
| DHCP WAN | Bail DHCP sur `R-LYCEE Ethernet0/1`, `198.51.100.2/24`, serveur `.1` | Bail `Bound`, durée 86400 s |
| Route par défaut | `S* 0.0.0.0/0` via `198.51.100.1` | Présente ; route statique, pas preuve d’apprentissage dynamique DHCP |
| NAT/PAT | PAT de VLAN 10/20/30 via adresse `Ethernet0/1` | Traductions ICMP et compteurs visibles pour un test du VLAN 30 |
| Filtrage | ACL `STUDENTS-IN` sur le VLAN 30 ; refus vers VLAN 10, accès VLAN 40 autorisé | VLAN 20 non testé ; règle finale `permit ... any` rend l’isolation incomplète/à revoir |
| Trunks / natif | Trunks actifs et VLAN natif 999 affiché | Sur `SW-EDU`, VLAN 999 manque dans `show vlan brief`; `Et0/3` sans VLAN en forwarding STP |
| Cible externe | `203.0.113.100` derrière `R-ISP` | Ping ICMP 5/5 observé ; réseau de documentation simulé |
| Sauvegarde | Fichier reçu est `show running-config` | Persistance non prouvée ; obtenir un état EVE-NG ou une preuve startup-config nettoyée |
| Modèles de configuration | Fichiers `*.example.cfg` maintenus comme exemples | Ajustés aux noms/adresses observés, mais incomplets et non équivalents à des exports réels |

## Synthèse des validations

Les résultats réussis, partiels, à diagnostiquer et non prouvés sont listés par identifiant dans [`../tests/validation.md`](../tests/validation.md). Les preuves et limites sont synthétisées dans [`../tests/results-eve-ng.md`](../tests/results-eve-ng.md). En particulier, ne pas transformer en réussite globale :

- l’inventaire VLAN/trunk de `SW-EDU` ;
- l’isolement des élèves vis-à-vis du VLAN 20 ;
- l’état STP du trunk `SW-EDU Et0/3` ;
- la sauvegarde persistante de la configuration.

## Actions avant de présenter le lab comme entièrement validé

1. Vérifier les VLAN et le SVI de gestion sur `SW-EDU`.
2. Examiner STP et l’intention du lien `Et0/3`.
3. Tester le flux élèves → personnel (VLAN 20) et corriger ou justifier la règle `permit ... any`.
4. Compléter les essais VLAN 40/99 selon le besoin du scénario.
5. Capturer séparément l’état de sauvegarde persistante ; ne pas republier de secrets.
