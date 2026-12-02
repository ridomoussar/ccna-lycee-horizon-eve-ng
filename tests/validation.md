# Matrice de validation — Lycée Horizon

Les statuts reflètent les preuves actuellement publiées et les précisions communiquées par l’auteur. **Réussi** désigne un résultat précis visible ; **partiel** indique une couverture ou une preuve incomplète ; **non prouvé** signifie qu’aucune preuve suffisante n’a été fournie. La [synthèse détaillée](results-eve-ng.md) explique les versions de preuves et leurs limites.

| ID | Vérification | Résultat observé | Statut | Preuve |
|---|---|---|---|---|
| T01 | État des interfaces | Interfaces LAN/WAN utiles majoritairement `up/up`. `Ethernet0/0.999` sur `R-LYCEE` apparaît `deleted/down`; cela ne constitue pas en soi un défaut si VLAN 999 reste un VLAN natif de couche 2 sans passerelle IP. L’état de tous les liens n’est pas validé indépendamment. | Partiel | [`02-etat-interfaces.txt`](../evidence/02-etat-interfaces.txt) |
| T02 | VLAN présents et ports d’accès | VLAN 10/20/30/40/99/999 listés sur `SW-CORE`, `SW-ADM` et dans la sortie corrigée de `SW-EDU`. Les ports d’accès documentés incluent VLAN 20/30 sur `SW-EDU`. | Réussi pour l’inventaire fourni | [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |
| T03 | Trunks, VLAN autorisés et natif | La sortie `04` annonce les trunks et le natif 999, mais sa liste « allowed and active » sur `SW-EDU` n’affiche que 20/30. La sortie corrigée `03` liste désormais les six VLAN et montre les instances STP sur `Et0/3`; il manque un nouveau `show interfaces trunk` pour confirmer l’état courant après correction. | Partiel — relevé trunk à actualiser | [`04-trunks.txt`](../evidence/04-trunks.txt), [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |
| T04 | Ping vers les passerelles | Cinq réponses ICMP depuis des clients des VLAN 10, 20 et 30 vers leurs passerelles. VLAN 40/99 non testés dans cette preuve. | Réussi pour VLAN 10/20/30 | [`06-passerelles.txt`](../evidence/06-passerelles.txt) |
| T05 | Communication dans le même VLAN | Student-A reçoit cinq réponses de `10.10.30.50` dans le VLAN 30. | Réussi | [`07-meme-vlan.txt`](../evidence/07-meme-vlan.txt) |
| T06 | Routage inter-VLAN | VLAN 10 → VLAN 20 (administration → enseignant `10.10.20.51`) : 5/5 réponses, résultat confirmé par l’auteur. VLAN 30 → VLAN 10 : 5 réponses ICMP « administratively prohibited ». VLAN 30 → VLAN 20 reste à tester directement, mais doit être autorisé pour les échanges élèves-enseignants. | Partiel — flux élèves → enseignants à confirmer | [`08-inter-vlan.txt`](../evidence/08-inter-vlan.txt) |
| T07 | DHCP LAN | `R-LYCEE` affiche des baux pour VLAN 10/20/30 ; les sorties clients confirment les paramètres DHCP dans ces VLAN. Aucun client VLAN 40/99 n’est montré. | Réussi pour VLAN 10/20/30 | [`09-dhcp-lan.txt`](../evidence/09-dhcp-lan.txt), [`05-adressage-clients.txt`](../evidence/05-adressage-clients.txt) |
| T08 | Bail DHCP WAN | `R-LYCEE Ethernet0/1` reçoit `198.51.100.2/24`, serveur/passerelle DHCP `198.51.100.1`, état `Bound`, bail 86400 s. | Réussi | [`10-dhcp-wan.txt`](../evidence/10-dhcp-wan.txt) |
| T09 | Route par défaut | Route `S* 0.0.0.0/0` via `198.51.100.1` sur `Ethernet0/1`. `S*` indique une route statique, pas une route apprise dynamiquement du DHCP. | Réussi, origine à noter | [`11-route-defaut.txt`](../evidence/11-route-defaut.txt) |
| T10 | Traduction NAT/PAT | Cinq entrées ICMP traduisent `10.10.30.51` en `198.51.100.2` vers `203.0.113.100`. | Réussi | [`12-nat-translations.txt`](../evidence/12-nat-translations.txt) |
| T11 | Statistiques NAT | Avant trafic : 0 hit ; après : 20 hits, 0 miss, pic de 5 traductions. | Réussi | [`13-nat-statistics.txt`](../evidence/13-nat-statistics.txt) |
| T12 | Cible externe du lab | Student-A reçoit cinq réponses ICMP de `203.0.113.100`. Cible simulée, pas Internet. | Réussi | [`14-cible-externe.txt`](../evidence/14-cible-externe.txt) |
| T13 | Trafic retour | T12 montre les réponses et T10 les traductions associées ; la note source n’est pas une mesure indépendante et aucune capture de paquets n’a été fournie. | Partiel — retour ICMP étayé | [`15-trafic-retour.txt`](../evidence/15-trafic-retour.txt) |
| T14 | ACL / flux filtrés | Élèves → VLAN 10 refusé et élèves → serveur VLAN 40 autorisé. L’accès élèves → enseignants (VLAN 20) est une exigence et la règle finale `permit ... any` le permet selon la configuration, mais aucun ping dédié n’est encore fourni ; cette règle autorise aussi d’autres destinations non explicitement refusées. | Partiel — test VLAN 30 → 20 à ajouter, sans bloquer ce flux | [`16-acl-flux.txt`](../evidence/16-acl-flux.txt), [`17-extrait-running-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-running-config-R-LYCEE-nettoye.txt) |
| T15 | Sauvegarde persistante | Seul un extrait nettoyé de `show running-config` est publié. Aucun `show startup-config` ni état de sauvegarde EVE-NG ne démontre la persistance. | Non prouvé | [`17-extrait-running-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-running-config-R-LYCEE-nettoye.txt) |
| T16 | État STP de `SW-EDU Et0/3` | `show spanning-tree int e0/3` affiche le rôle `Altn` et l’état `BLK` pour VLAN 10/20/30/40/99/999. Cela correspond au blocage STP d’un chemin redondant dans la topologie triangulaire et à la prévention de boucle ; ce n’est pas un trunk défaillant. | Réussi — chemin alternatif bloqué | [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |

La capture originale de topologie est [`01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). La documentation l’affiche sans retouche à la place du diagramme logique.

## Suites de validation

1. Refaire `show interfaces trunk` après la correction des VLAN pour actualiser le relevé T03, notamment la liste active sur `SW-EDU`.
2. Depuis un client VLAN 30, tester le ping vers `Teacher-A` (`10.10.20.51`) afin de prouver le flux élèves → enseignement requis.
3. Si l’ACL est resserrée, conserver explicitement l’autorisation VLAN 30 → VLAN 20 et les autres flux nécessaires ; ne pas interpréter le test VLAN 10 → 20 comme un test VLAN 30 → 20.
4. Obtenir une preuve distincte de sauvegarde persistante sans publier de secrets.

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
