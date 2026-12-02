# Matrice de validation — Lycée Horizon

Les statuts reflètent les preuves actuellement publiées et les précisions communiquées par l’auteur. **Réussi** désigne un résultat précis visible ; **partiel** indique une couverture ou une preuve incomplète ; **non prouvé** signifie qu’aucune preuve suffisante n’a été fournie. La [synthèse détaillée](results-eve-ng.md) explique les versions de preuves et leurs limites.

| ID | Vérification | Résultat observé | Statut | Preuve |
|---|---|---|---|---|
| T01 | État des interfaces | Les sous-interfaces LAN de `R-LYCEE`, son WAN, les deux interfaces de `R-ISP` et les interfaces de commutation affichées sont `up/up`; `Ethernet0/0.999` est maintenant `up/up`. `Ethernet0/2` et `Ethernet0/3` des routeurs sont administrativement arrêtées, sans preuve qu’elles soient utilisées. | Réussi pour les interfaces utiles observées | [`02-etat-interfaces.txt`](../evidence/02-etat-interfaces.txt) |
| T02 | VLAN présents et ports d’accès | VLAN 10/20/30/40/99/999 listés sur `SW-CORE`, `SW-ADM` et dans la sortie corrigée de `SW-EDU`. Les ports d’accès documentés incluent VLAN 20/30 sur `SW-EDU`. | Réussi pour l’inventaire fourni | [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |
| T03 | Trunks, VLAN autorisés et natif | Les trunks observés sont opérationnels, natif 999, avec les VLAN 10/20/30/40/99/999 autorisés et actifs. Sur `SW-EDU Et0/3`, `none` est en forwarding STP parce que le port est le chemin alternatif bloqué (`Altn/BLK`), et non parce que le trunk manque les VLAN. | Réussi pour les trunks observés | [`04-trunks.txt`](../evidence/04-trunks.txt), [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |
| T04 | Ping vers les passerelles | Cinq réponses ICMP depuis des clients des VLAN 10, 20 et 30 vers leurs passerelles. VLAN 40/99 non testés dans cette preuve. | Réussi pour VLAN 10/20/30 | [`06-passerelles.txt`](../evidence/06-passerelles.txt) |
| T05 | Communication dans le même VLAN | Student-A reçoit cinq réponses de `10.10.30.50` dans le VLAN 30. | Réussi | [`07-meme-vlan.txt`](../evidence/07-meme-vlan.txt) |
| T06 | Routage inter-VLAN | VLAN 10 → VLAN 20 (administration → enseignant `10.10.20.51`) : 5/5. VLAN 30 → VLAN 20 (élèves → enseignant) : 5/5. VLAN 30 → VLAN 10 : refus ICMP « administratively prohibited ». | Réussi pour les flux testés | [`08-inter-vlan.txt`](../evidence/08-inter-vlan.txt), [`16-acl-flux.txt`](../evidence/16-acl-flux.txt) |
| T07 | DHCP LAN | `R-LYCEE` affiche des baux pour VLAN 10/20/30 ; les sorties clients confirment les paramètres DHCP dans ces VLAN. Aucun client VLAN 40/99 n’est montré. | Réussi pour VLAN 10/20/30 | [`09-dhcp-lan.txt`](../evidence/09-dhcp-lan.txt), [`05-adressage-clients.txt`](../evidence/05-adressage-clients.txt) |
| T08 | Bail DHCP WAN | `R-LYCEE Ethernet0/1` reçoit `198.51.100.2/24`, serveur/passerelle DHCP `198.51.100.1`, état `Bound`, bail 86400 s. | Réussi | [`10-dhcp-wan.txt`](../evidence/10-dhcp-wan.txt) |
| T09 | Route par défaut | Route `S* 0.0.0.0/0` via `198.51.100.1` sur `Ethernet0/1`. `S*` indique une route statique, pas une route apprise dynamiquement du DHCP. | Réussi, origine à noter | [`11-route-defaut.txt`](../evidence/11-route-defaut.txt) |
| T10 | Traduction NAT/PAT | Cinq entrées ICMP traduisent `10.10.30.51` en `198.51.100.2` vers `203.0.113.100`. | Réussi | [`12-nat-translations.txt`](../evidence/12-nat-translations.txt) |
| T11 | Statistiques NAT | Avant trafic : 0 hit ; après : 20 hits, 0 miss, pic de 5 traductions. | Réussi | [`13-nat-statistics.txt`](../evidence/13-nat-statistics.txt) |
| T12 | Cible externe du lab | Student-A reçoit cinq réponses ICMP de `203.0.113.100`. Cible simulée, pas Internet. | Réussi | [`14-cible-externe.txt`](../evidence/14-cible-externe.txt) |
| T13 | Trafic retour | Le ping de Student-A vers `203.0.113.100` reçoit cinq réponses, ce qui démontre le retour ICMP jusqu’au client. Les traductions PAT correspondantes sont également documentées, mais pas capturées immédiatement après ce ping précis. | Réussi pour le retour ICMP observé | [`16-acl-flux.txt`](../evidence/16-acl-flux.txt), [`12-nat-translations.txt`](../evidence/12-nat-translations.txt) |
| T14 | ACL / flux filtrés | Élèves → VLAN 10 refusé ; VLAN 20 (enseignant), VLAN 40 (serveur) et cible externe autorisés, chacun avec 5 réponses. Les compteurs ACL confirment les règles touchées. La règle finale `permit ... any` permet la sortie vers la cible, mais aussi toute autre destination non explicitement refusée ; VLAN 99 n’a pas de ping de destination dans la preuve. | Réussi pour les flux testés ; couverture VLAN 99 à distinguer | [`16-acl-flux.txt`](../evidence/16-acl-flux.txt), [`17-extrait-startup-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-startup-config-R-LYCEE-nettoye.txt) |
| T15 | Sauvegarde persistante | Une sortie `show startup-config` est fournie ; l’extrait public nettoyé montre la configuration réseau enregistrée, y compris l’ACL mise à jour. Il s’agit d’un extrait, pas d’un export complet, et l’état de sauvegarde du projet EVE-NG lui-même n’est pas montré. | Réussi pour la configuration startup du routeur | [`17-extrait-startup-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-startup-config-R-LYCEE-nettoye.txt) |
| T16 | État STP de `SW-EDU Et0/3` | `show spanning-tree int e0/3` affiche le rôle `Altn` et l’état `BLK` pour VLAN 10/20/30/40/99/999. Cela correspond au blocage STP d’un chemin redondant dans la topologie triangulaire et à la prévention de boucle ; ce n’est pas un trunk défaillant. | Réussi — chemin alternatif bloqué | [`03-vlans-ports.txt`](../evidence/03-vlans-ports.txt) |

La capture originale de topologie est [`01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). La documentation l’affiche sans retouche à la place du diagramme logique. Les services HTTP et DNS ne font pas partie des objectifs du projet.

## Suites de validation

1. Pour relier explicitement la traduction PAT au même essai, lancer depuis Student-A `ping 203.0.113.100`, puis immédiatement sur `R-LYCEE` `show ip nat translations`; `show ip nat statistics` est facultatif.
2. Si l’ACL est resserrée, conserver explicitement l’autorisation VLAN 30 → VLAN 20, VLAN 40 et la sortie externe nécessaire ; ne pas laisser entendre que `permit ... any` ne permet que ces destinations.
3. Un ping dédié vers VLAN 99 peut préciser la couverture du refus déjà présent dans l’ACL. Aucun test HTTP ou DNS n’est attendu dans le périmètre de ce projet.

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
