# Décisions et état du lab

Ce document distingue le scénario de conception, les observations actuelles d’EVE-NG et les éléments qui restent à confirmer. Le projet représente un lab fictif.

## Décisions et observations

| Sujet | Observation issue des preuves | État / suite |
|---|---|---|
| Équipements | `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, `SVR-EDU`, serveur externe simulé | Noms confirmés par capture et sorties |
| Segmentation | VLAN 10 ADMIN, 20 STAFF/enseignement, 30 STUDENTS, 40 SERVERS, 99 MANAGEMENT, 999 NATIVE | Les six VLAN sont listés sur les trois switches dans la sortie corrigée |
| Routage inter-VLAN | Sous-interfaces 802.1Q sur `R-LYCEE` | Passerelles 10/20/30 répondent ; VLAN10→20 passe ; VLAN30→10 est bloqué |
| Communication élèves-enseignants | Les élèves VLAN 30 doivent joindre les enseignants VLAN 20 | Règle `permit ... any` l’autorise théoriquement ; test direct vers un poste enseignant à ajouter |
| DHCP LAN | Pools sur `R-LYCEE` pour VLAN 10/20/30 | Baux/clients observés ; VLAN 40/99 non démontrés |
| DHCP WAN | `R-LYCEE Ethernet0/1` reçoit `198.51.100.2/24` du serveur `.1` | Bail `Bound`, durée 86400 s |
| Route par défaut | `S* 0.0.0.0/0` via `198.51.100.1` | Présente, mais route statique, pas preuve d’apprentissage dynamique DHCP |
| NAT/PAT | PAT de VLAN 10/20/30 via `Ethernet0/1` | Traductions/compteurs visibles pour un ping du VLAN 30 |
| Filtrage | ACL `STUDENTS-IN` sur VLAN 30 ; refus VLAN 10 et accès VLAN 40 observés | VLAN 20 doit rester accessible aux élèves ; `permit ... any` est plus large que ce besoin et le flux direct n’est pas encore testé |
| Trunks / natif | Natif 999 et VLAN autorisés visibles dans l’ancien relevé trunk | Sortie corrigée confirme VLAN présents ; `SW-EDU Et0/3` est `Altn/BLK` pour six VLAN, cohérent avec le chemin redondant ; refaire `show interfaces trunk` |
| Cible externe | `203.0.113.100` derrière `R-ISP` | Ping ICMP 5/5 ; réseau de documentation simulé |
| Sauvegarde | Fichier reçu est `show running-config` | Persistance non prouvée ; obtenir un état EVE-NG ou une preuve startup-config nettoyée |
| Illustration | Capture EVE-NG originale fournie | Utilisée telle quelle à la place du diagramme logique dans la documentation |

## Synthèse des validations

Les statuts détaillés figurent dans [`../tests/validation.md`](../tests/validation.md) et les résultats dans [`../tests/results-eve-ng.md`](../tests/results-eve-ng.md). T02 et T16 sont maintenant appuyés par la sortie corrigée. T03 attend un relevé trunk courant ; T14 attend un ping direct VLAN 30 → poste enseignant VLAN 20. Ne pas bloquer cet accès dans une éventuelle modification ACL.

## Actions restantes

1. Recueillir `show interfaces trunk` sur les trois switches après la correction des VLAN.
2. Tester Student-A (VLAN 30) vers Teacher-A (`10.10.20.51`, VLAN 20).
3. Si l’ACL est resserrée, conserver explicitement l’accès élèves → enseignants et les autres flux nécessaires.
4. Compléter les essais VLAN 40/99 si le scénario l’exige.
5. Prouver séparément la sauvegarde persistante, sans publier de secrets.
