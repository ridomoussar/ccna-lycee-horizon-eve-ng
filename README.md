# Lycée Horizon — lab réseau de campus

**Projet de laboratoire CCNA · EVE-NG · Routage, commutation et sécurité**

Ce dépôt documente un lab pédagogique **fictif** de réseau de campus. Il présente la segmentation VLAN, le routage inter-VLAN, DHCP, NAT/PAT et des contrôles ACL. Ce portfolio technique ne décrit pas l’infrastructure d’un établissement réel ni une configuration de production.

> **État des preuves :** les tests sont classés comme réussis, partiels ou non prouvés dans la [matrice T01–T16](tests/validation.md) et la [synthèse détaillée](tests/results-eve-ng.md). Les VLAN 10/20/30/40/99/999 sont maintenant tous listés sur les trois commutateurs dans la sortie corrigée. Le port `SW-EDU Et0/3` est indiqué `Altn/BLK` en STP sur ces VLAN, ce qui correspond à un lien redondant bloqué pour prévenir une boucle. La sauvegarde persistante, elle, reste non prouvée.

## Topologie observée dans EVE-NG

![Capture originale de la topologie EVE-NG, affichée sans retouche](evidence/01-topologie-eve-ng.png)

La capture originale est utilisée telle quelle à la place du diagramme logique comme illustration principale. Elle montre `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, le serveur interne `SVR-EDU` (`10.10.40.10`) et la cible externe simulée (`203.0.113.100`). Les plages `198.51.100.0/24` et `203.0.113.0/24` sont réservées à la documentation (TEST-NET), pas des adresses Internet réelles.

## Segmentation et adressage observés

| VLAN / réseau | Usage | Sous-réseau | Passerelle / observation |
|---|---|---|---|
| 10 | ADMIN | `10.10.10.0/24` | `10.10.10.1` |
| 20 | STAFF / enseignement | `10.10.20.0/24` | `10.10.20.1` |
| 30 | STUDENTS | `10.10.30.0/23` | `10.10.30.1` |
| 40 | SERVERS | `10.10.40.0/24` | `10.10.40.1`; `SVR-EDU` : `.10` |
| 99 | MANAGEMENT | `10.10.99.0/24` | `10.10.99.1`; SVI de gestion `.2–.4` |
| 999 | NATIVE | — | Présent sur `SW-CORE`, `SW-ADM` et `SW-EDU` dans la sortie corrigée |
| WAN | `R-LYCEE` ↔ `R-ISP` | `198.51.100.0/24` | Bail `R-LYCEE` : `.2`; `R-ISP` : `.1` |
| Externe simulé | `R-ISP` ↔ serveur | `203.0.113.0/24` | `R-ISP` : `.1`; serveur : `.100` |

## Résumé des validations

- **Réussis dans le périmètre testé :** inventaire des VLAN sur les trois switches ; STP `SW-EDU Et0/3` en rôle alternatif bloqué pour VLAN 10/20/30/40/99/999 ; pings vers les passerelles VLAN 10/20/30 ; ping même-VLAN ; communication VLAN 10 → VLAN 20 (administration vers enseignement) ; DHCP LAN VLAN 10/20/30 et DHCP WAN ; route par défaut ; NAT/PAT ; ping ICMP vers `203.0.113.100`.
- **Partiels :** l’état courant des trunks nécessite un relevé actualisé : l’ancien `04-trunks.txt` ne montre que 20/30 actifs sur `SW-EDU`, alors que la sortie corrigée des VLAN et STP montre maintenant les six VLAN. Le flux élèves → enseignants (VLAN 30 → VLAN 20) est requis mais n’a pas encore sa preuve de ping dédiée. La règle ACL `permit ... any` le permet selon la configuration observée, mais est plus large que ce seul besoin.
- **Également observé :** le ping élèves → administration (VLAN 10) est bloqué, et le ping élèves → serveur VLAN 40 réussit. Ces deux résultats ne suffisent pas à caractériser toutes les règles ACL.
- **Non prouvé :** sauvegarde persistante ; le fichier source était une `running-config`, pas une preuve `startup-config` ou une sauvegarde EVE-NG.

La topologie n’implique pas que tous les services ou flux sont validés. Consulte la [synthèse](tests/results-eve-ng.md), la [matrice](tests/validation.md) et le [guide des preuves](evidence/README.md).

## Équipements du lab

| Équipement | Fonction observée |
|---|---|
| `R-LYCEE` | Sous-interfaces 802.1Q, DHCP LAN, client DHCP WAN, NAT/PAT et ACL étudiants |
| `R-ISP` | Bail DHCP WAN et routage vers le réseau externe simulé |
| `SW-CORE` | Commutation de distribution et trunks |
| `SW-ADM` | Accès bâtiment administratif |
| `SW-EDU` | Accès bâtiment pédagogique ; `Et0/3` est un port STP alternatif bloqué |
| `SVR-EDU` | Serveur interne `10.10.40.10` |
| Remote server | Cible ICMP de lab `203.0.113.100` |

## Structure

```text
.
├── docs/                 # Architecture et décisions
├── configs/              # Modèles d’exemple, nettoyés et à adapter
├── tests/                # Matrice et synthèse des résultats
├── evidence/             # Capture EVE-NG originale et preuves nettoyées
└── images/               # Copie de la capture affichée dans la documentation
```

## Suite du lab

1. Recueillir à nouveau `show interfaces trunk` sur les trois switches pour actualiser la preuve de l’état actif après la correction des VLAN.
2. Tester explicitement un poste élèves du VLAN 30 vers un poste enseignant du VLAN 20 (par exemple `Student-A` → `Teacher-A`, `10.10.20.51`). Cet accès est requis et ne doit pas être supprimé lors d’une éventuelle revue ACL.
3. Si l’ACL doit être restreinte, remplacer la règle générale par des autorisations ciblées en conservant explicitement les flux élèves → enseignants et les autres destinations nécessaires.
4. Obtenir une preuve de sauvegarde persistante distincte de `running-config`, puis l’expurger avant publication.

Les fichiers `*.example.cfg` sont des modèles adaptés aux observations, **pas des exports complets**. Consulte [`configs/README.md`](configs/README.md) avant réutilisation.
