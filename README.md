# Lycée Horizon — lab réseau de campus

**Projet de laboratoire CCNA · EVE-NG · Routage, commutation et sécurité**

Ce dépôt documente un lab pédagogique **fictif** de réseau de campus. Il présente la segmentation VLAN, le routage inter-VLAN, DHCP, NAT/PAT et des contrôles ACL. Ce portfolio technique ne décrit pas l’infrastructure d’un établissement réel ni une configuration de production.

> **État des preuves :** les tests sont classés dans la [matrice T01–T16](tests/validation.md) et la [synthèse détaillée](tests/results-eve-ng.md). Les trunks autorisent les six VLAN, le ping élèves → enseignant VLAN 20 réussit, et `SW-EDU Et0/3` est le chemin redondant `Altn/BLK`. Une sortie `show startup-config` nettoyée prouve la présence de la configuration de démarrage du routeur ; la sauvegarde du fichier de projet EVE-NG lui-même n’est pas établie.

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

- **Réussis dans le périmètre testé :** état des interfaces utiles, VLAN et trunks, STP `SW-EDU Et0/3` `Altn/BLK`, pings vers les passerelles VLAN 10/20/30, ping même-VLAN, flux VLAN 10 → VLAN 20, flux élèves VLAN 30 → enseignant VLAN 20, DHCP LAN/WAN, route par défaut, NAT/PAT et ping retour ICMP vers la cible simulée `203.0.113.100`. Une sortie startup-config du routeur est également fournie.
- **Limite ACL :** élèves → VLAN 10 est refusé ; élèves → VLAN 20, VLAN 40 et cible externe réussit. La règle finale `permit ... any` autorise ces flux, mais également toute autre destination qui n’est pas refusée explicitement ; un essai de destination VLAN 99 n’est pas présenté de bout en bout.
- **Corrélation NAT facultative :** le ping externe 5/5 est déjà dans les preuves. Pour relier la table PAT au même essai, refaire ce ping puis lancer immédiatement `show ip nat translations` sur `R-LYCEE`.

Les services HTTP et DNS ne sont pas des objectifs du projet. Consulte la [synthèse](tests/results-eve-ng.md), la [matrice](tests/validation.md) et le [guide des preuves](evidence/README.md) pour le périmètre détaillé.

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

1. Pour une corrélation du même essai ICMP/PAT : sur Student-A, `ping 203.0.113.100`, puis immédiatement sur `R-LYCEE`, `show ip nat translations`.
2. Si une politique ACL de moindre privilège est souhaitée, délimiter explicitement les autres réseaux internes avant la règle générale `permit ... any`, sans bloquer les flux testés VLAN 20, VLAN 40 et externe.
3. Tester directement une destination VLAN 99 si sa couverture de bout en bout est nécessaire. Aucun test HTTP ou DNS n’est attendu pour ce projet.

Les fichiers `*.example.cfg` sont des modèles adaptés aux observations, **pas des exports complets**. Consulte [`configs/README.md`](configs/README.md) avant réutilisation.
