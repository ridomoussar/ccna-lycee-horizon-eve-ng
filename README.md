# Lycée Horizon — lab réseau de campus

**Projet de laboratoire CCNA · EVE-NG · Routage, commutation et sécurité**

Ce dépôt documente un lab pédagogique **fictif** de réseau de campus. Il présente une topologie EVE-NG, la segmentation VLAN, le routage inter-VLAN, DHCP, NAT/PAT et des contrôles ACL. Il s’agit d’un portfolio technique, pas de l’infrastructure d’un établissement réel ni d’une configuration de production.

> **État des preuves :** l’archive de tests fournie a été examinée et les éléments publiables sont intégrés. Plusieurs vérifications sont réussies, certaines sont partielles ou demandent un diagnostic, et la persistance de la configuration n’est pas prouvée. Voir la [matrice T01–T16](tests/validation.md) et la [synthèse détaillée](tests/results-eve-ng.md). Aucun résultat manquant n’est supposé réussi.

## Topologie observée

![Capture de la topologie EVE-NG du lab Lycée Horizon](evidence/01-topologie-eve-ng.png)

La capture montre `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, le serveur interne `SVR-EDU` (`10.10.40.10`) et une cible externe simulée (`203.0.113.100`). Les sorties CLI confirment notamment le WAN `198.51.100.2/24` sur `R-LYCEE Ethernet0/1`, avec `R-ISP` à `198.51.100.1`. Les plages `198.51.100.0/24` et `203.0.113.0/24` sont réservées à la documentation (TEST-NET) ; elles ne sont pas des adresses Internet réelles.

## Segmentation et adressage observés

| VLAN / réseau | Usage dans le scénario | Sous-réseau | Passerelle / observation |
|---|---|---|---|
| 10 | ADMIN | `10.10.10.0/24` | `10.10.10.1` |
| 20 | STAFF | `10.10.20.0/24` | `10.10.20.1` |
| 30 | STUDENTS | `10.10.30.0/23` | `10.10.30.1` |
| 40 | SERVERS | `10.10.40.0/24` | `10.10.40.1`; `SVR-EDU` : `.10` |
| 99 | MANAGEMENT | `10.10.99.0/24` | `10.10.99.1`; SVI de gestion observés `.2–.4` |
| 999 | NATIVE | — | Présent sur `SW-CORE`/`SW-ADM`; absent de `show vlan brief` sur `SW-EDU` |
| WAN | `R-LYCEE` ↔ `R-ISP` | `198.51.100.0/24` | Bail `R-LYCEE` : `.2`; `R-ISP` : `.1` |
| Externe simulé | `R-ISP` ↔ serveur | `203.0.113.0/24` | `R-ISP` : `.1`; serveur : `.100` |

Le VLAN 999 manquant sur `SW-EDU` et l’état STP du trunk `Et0/3` font partie des points à résoudre, pas des résultats positifs.

## Résumé des validations

- **Réussis dans le périmètre testé :** pings vers passerelles VLAN 10/20/30 ; ping entre deux clients VLAN 30 ; baux DHCP LAN VLAN 10/20/30 et bail DHCP WAN ; présence de la route par défaut ; traductions et compteurs NAT ; ping ICMP vers `203.0.113.100`.
- **Partiels :** inventaire des interfaces/VLAN/trunks ; deux seuls flux inter-VLAN testés ; trafic retour étayé par ping et table NAT mais sans capture indépendante ; ACL testée sur deux destinations seulement. La règle `permit ... any` de `STUDENTS-IN` peut laisser passer les élèves vers VLAN 20, qui n’a pas été testé.
- **À diagnostiquer :** aucun VLAN en forwarding STP sur `SW-EDU Et0/3` ; VLAN 40/99/999 absents de la sortie `show vlan brief` de `SW-EDU`.
- **Non prouvé :** sauvegarde persistante ; le fichier source était une `running-config`, pas une preuve `startup-config` ou une sauvegarde EVE-NG.

La synthèse n’affirme pas que tous les VLAN ou services sont validés. Les preuves texte sont listées dans [`evidence/`](evidence/README.md) et les résultats complets dans [`tests/results-eve-ng.md`](tests/results-eve-ng.md).

## Équipements du lab

| Équipement | Fonction attestée / rôle dans le schéma |
|---|---|
| `R-LYCEE` | Sous-interfaces 802.1Q, DHCP LAN, client DHCP WAN, NAT/PAT et ACL étudiants |
| `R-ISP` | Bail DHCP WAN et routage vers le réseau externe simulé |
| `SW-CORE` | Commutation de distribution et trunks |
| `SW-ADM` | Accès bâtiment administratif |
| `SW-EDU` | Accès bâtiment pédagogique ; trunk `Et0/3` à diagnostiquer côté STP |
| `SVR-EDU` | Serveur interne `10.10.40.10` |
| Remote server | Cible ICMP de lab `203.0.113.100` |

## Structure

```text
.
├── docs/                 # Architecture et décisions
├── configs/              # Modèles d’exemple, nettoyés et à adapter
├── tests/                # Matrice et synthèse des résultats
├── evidence/             # Capture EVE-NG et preuves nettoyées
└── images/               # Source Mermaid et rendu de la topologie
```

## Reproduire et poursuivre le lab

1. Recréer les nœuds et liens dans EVE-NG avec des images auxquelles tu as légalement accès.
2. Comparer les interfaces et VLAN à la [topologie](docs/architecture.md) et aux preuves actuelles.
3. Diagnostiquer le VLAN 999 et l’état STP de `SW-EDU Et0/3`; vérifier les besoins VLAN 40/99 sur ce switch.
4. Tester explicitement les flux élèves → VLAN 20 et les autres politiques requises ; revoir la règle `permit ... any` avant de revendiquer une isolation.
5. Vérifier une sauvegarde persistante distincte de la running-config, puis ajouter toute nouvelle preuve après expurgation.

Les fichiers `*.example.cfg` restent des modèles de travail adaptés aux valeurs observées, **pas des exports complets de la maquette**. Consulte [`configs/README.md`](configs/README.md) et [`evidence/README.md`](evidence/README.md) avant publication.
