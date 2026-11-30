# Plan de validation — Projet Lycée Horizon

Remplir la colonne résultat après exécution. Ne pas remplacer un échec par un résultat attendu : enregistrer l’observation, diagnostiquer puis refaire le test après correction. Ajouter les extraits de sortie pertinents dans `evidence/`.

| ID | Vérification | Commande / méthode | Résultat observé |
|---|---|---|---|
| T01 | Interfaces physiques actives et bons liens | `show ip interface brief` (routeurs) ; état interfaces switch | À mesurer |
| T02 | VLAN présents et ports d’accès associés | `show vlan brief` | À mesurer |
| T03 | Trunks et VLAN autorisés | `show interfaces trunk` | À mesurer |
| T04 | Le client atteint sa passerelle | Ping depuis chaque VPCS | À mesurer |
| T05 | Hôtes du même VLAN communiquent | Ping entre deux hôtes du même VLAN, si disponibles | À mesurer |
| T06 | Routage inter-VLAN | Ping entre VLANs autorisés | À mesurer |
| T07 | DHCP LAN | Renouveler l’adresse du client ; vérifier lease/binding | À mesurer — indiquer où se trouve le serveur/pool |
| T08 | R1-LYCEE obtient son adresse WAN via DHCP | Vérifier le bail côté R1-ISP et l’adresse de l’interface côté R1-LYCEE | À mesurer — consigner adresse/mask/durée (masquer si besoin) |
| T09 | Route par défaut WAN | `show ip route` sur R1-LYCEE | À mesurer — préciser si reçue/configurée statiquement |
| T10 | Génération de traduction NAT/PAT | Générer un trafic sortant puis `show ip nat translations` | À mesurer |
| T11 | Statistiques NAT | `show ip nat statistics` | À mesurer |
| T12 | Connectivité vers une cible externe de lab | Ping/connexion vers serveur externe derrière ISP | À mesurer — préciser la cible et le protocole |
| T13 | Comportement de retour du trafic | Vérifier réponse du service distant et table NAT | À mesurer |
| T14 | Sécurité/ACL, si configurée | `show access-lists` et essais autorisé/refusé | À mesurer |
| T15 | Sauvegarde de configuration | `show startup-config` ou sauvegarde EVE‑NG | À mesurer |

## Fiche détaillée de résultat

Copier une fiche par test important :

```text
ID : T__
Date/heure :
Source / destination :
Configuration ou hypothèse testée :
Commande exécutée :
Résultat exact :
Interprétation :
Correction éventuelle :
Résultat après correction :
Fichier de preuve associé :
```

## Diagnostic recommandé si le NAT ne fonctionne pas

1. Vérifier l’adresse WAN et l’état de l’interface de R1-LYCEE.
2. Vérifier la route par défaut et le next-hop.
3. Vérifier les routes LAN connectées et les passerelles des clients.
4. Vérifier que l’interface côté LAN est marquée `ip nat inside` et la WAN `ip nat outside`.
5. Vérifier que la liste utilisée par la règle NAT correspond bien aux IP source des hôtes.
6. Générer un nouveau trafic après avoir effacé ou observé l’état des translations.
7. Vérifier les traductions et compteurs NAT.
8. Vérifier que R1-ISP peut acheminer le trafic retour et que la cible externe répond.

Commandes potentiellement utiles selon IOS : `show ip interface brief`, `show ip route`, `show ip dhcp binding`, `show dhcp lease`, `show ip nat translations`, `show ip nat statistics`, `show access-lists`, `ping`, `traceroute`. Certaines commandes ne sont pas prises en charge par toutes les images.
