# Matrice de validation — Lycée Horizon

Les statuts ci-dessous reflètent uniquement les sorties et la capture fournies dans `projet1.zip`. **Réussi** signifie que le résultat précis attendu par le test est visible ; **partiel** signifie qu’une partie est démontrée mais qu’une lacune, anomalie ou couverture incomplète subsiste ; **non prouvé** signifie qu’aucune preuve suffisante n’a été fournie. La synthèse commentée est dans [`results-eve-ng.md`](results-eve-ng.md).

| ID | Vérification | Résultat observé | Statut | Preuve |
|---|---|---|---|---|
| T01 | État des interfaces | Interfaces LAN/WAN des routeurs et liens listés sont majoritairement `up/up`. `Ethernet0/0.999` de `R-LYCEE` est `deleted/down`; certains ports sont administrativement arrêtés. | Partiel | [`02-etat-interfaces.txt`](../evidence/02-etat-interfaces.txt) |
| T02 | VLAN et ports d’accès | VLAN 10/20/30/40/99/999 visibles sur `SW-CORE`; `SW-ADM` a 10/20/30/40/99/999. Sur `SW-EDU`, le relevé montre seulement VLAN 1/20/30 et VLAN 999/40/99 sont absents de `show vlan brief`. | Partiel | [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |
| T03 | Trunks, VLAN autorisés et natif | Trunks affichés en `trunking`, natif 999 et liste autorisée 10,20,30,40,99,999. Sur `SW-EDU`, seuls 20/30 sont actifs et `Et0/3` n’a aucun VLAN en forwarding STP. | Partiel | [`04-trunks.txt`](../evidence/04-trunks.txt) |
| T04 | Ping vers les passerelles | Réponses ICMP de cinq paquets depuis un client chacun des VLAN 10, 20 et 30 vers sa passerelle. VLAN 40/99 non testés dans cette preuve. | Réussi pour VLAN 10/20/30 | [`06-passerelles.txt`](../evidence/06-passerelles.txt) |
| T05 | Communication dans le même VLAN | Student-A reçoit cinq réponses de `10.10.30.50` dans le VLAN 30. | Réussi | [`07-meme-vlan.txt`](../evidence/07-meme-vlan.txt) |
| T06 | Routage inter-VLAN | Le ping Administration → Personnel réussit (5/5). Le ping Élèves → Administration est bloqué (5 réponses « administratively prohibited »). Les autres flux ne sont pas évalués. | Partiel — 2 flux observés | [`08-inter-vlan.txt`](../evidence/08-inter-vlan.txt) |
| T07 | DHCP LAN | `R-LYCEE` affiche des baux pour les VLAN 10/20/30 et les sorties clients confirment des paramètres DHCP dans ces VLAN. Aucun bail client pour VLAN 40/99 n’est montré. | Réussi pour VLAN 10/20/30 | [`09-dhcp-lan.txt`](../evidence/09-dhcp-lan.txt), [`05-adressage-clients.txt`](../evidence/05-adressage-clients.txt) |
| T08 | Bail DHCP WAN | `R-LYCEE Ethernet0/1` est `198.51.100.2/24`, état `Bound`, serveur/passerelle DHCP `198.51.100.1`, bail 86400 s. | Réussi | [`10-dhcp-wan.txt`](../evidence/10-dhcp-wan.txt) |
| T09 | Route par défaut | La route `S* 0.0.0.0/0` via `198.51.100.1` sur `Ethernet0/1` est présente. Le marqueur `S*` indique une route statique configurée, pas une route apprise dynamiquement du DHCP. | Réussi, origine à noter | [`11-route-defaut.txt`](../evidence/11-route-defaut.txt) |
| T10 | Traduction NAT/PAT | Cinq entrées ICMP traduisent `10.10.30.51` en `198.51.100.2` vers `203.0.113.100`. | Réussi | [`12-nat-translations.txt`](../evidence/12-nat-translations.txt) |
| T11 | Statistiques NAT | Avant trafic : 0 hit. Après : 20 hits, 0 misses, pic de 5 traductions. | Réussi | [`13-nat-statistics.txt`](../evidence/13-nat-statistics.txt) |
| T12 | Cible externe du lab | Student-A reçoit cinq réponses ICMP de `203.0.113.100`. Il s’agit d’un réseau de test simulé, non d’Internet. | Réussi | [`14-cible-externe.txt`](../evidence/14-cible-externe.txt) |
| T13 | Trafic retour | Le ping T12 reçoit des réponses et T10 montre les traductions associées. La note source « retour bon » n’est pas une sortie indépendante ; pas de capture de paquets fournie. | Partiel — retour étayé par T10/T12 | [`15-trafic-retour.txt`](../evidence/15-trafic-retour.txt) |
| T14 | ACL / flux filtrés | L’ACL `STUDENTS-IN` bloque les élèves vers VLAN 10 (testé) et autorise vers VLAN 40 (testé). Aucun test vers VLAN 20 ; une règle finale `permit ... any` peut autoriser ce flux. | Partiel — sécurité à compléter | [`16-acl-flux.txt`](../evidence/16-acl-flux.txt) |
| T15 | Sauvegarde persistante de configuration | Seul un extrait nettoyé de `show running-config` est fourni. Aucun `show startup-config` ni état de sauvegarde EVE-NG n’atteste la persistance. | Non prouvé | [`17-extrait-running-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-running-config-R-LYCEE-nettoye.txt) |
| T16 | STP sur le lien `SW-EDU Et0/3` | `show interfaces trunk` annonce le trunk, mais aucun VLAN n’est en état forwarding sur `Et0/3`. La cause et l’intention (lien bloqué/redondant ou anomalie) restent à établir avec un relevé STP détaillé. | Partiel — diagnostic requis | [`04-trunks.txt`](../evidence/04-trunks.txt) |

La capture de topologie est [`01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). Les noms des clients et les ports visibles sur l’image sont ceux de la maquette ; les ports représentés ne remplacent pas la vérification CLI de chaque liaison.

## Actions restantes prioritaires

1. Dans `SW-EDU`, vérifier/créer les VLAN nécessaires, notamment le VLAN natif 999 et les VLAN 40/99 si le design les exige ; confirmer la cohérence du SVI VLAN 99.
2. Examiner STP (`show spanning-tree`, détail des ports et voisins) pour `SW-EDU Et0/3` et confirmer si le non-forwarding est prévu.
3. Tester depuis le VLAN 30 l’accès au VLAN 20, puis corriger ou documenter l’ACL : sa règle finale `permit ... any` ne réalise pas une isolation générale des élèves.
4. Obtenir une preuve distincte de sauvegarde (état EVE-NG ou comparaison pertinente avec `startup-config`) sans publier de secrets.
5. Compléter les tests des VLAN 40/99 et des autres flux inter-VLAN requis.

## Fiche de résultat pour de prochains essais

```text
ID : T__
Date/heure et fuseau (si connus) :
Équipement(s) :
Source / destination :
Commande / méthode :
Résultat exact :
Interprétation / statut :
Correction et résultat après correction :
Preuve associée :
```
