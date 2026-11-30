# Plan de validation — Projet Lycée Horizon

Remplir la colonne résultat seulement après exécution. Ne remplace pas un échec par le résultat attendu : consigne l’observation, diagnostique puis refais le test après correction. Les noms de fichiers ci-dessous sont des repères pour les preuves à déposer dans [`../evidence/`](../evidence/README.md). Pour les consignes de capture et de nettoyage, consulte le [guide des preuves](../evidence/README.md).

| ID | Vérification | Commande / méthode | Résultat observé | Preuve à joindre |
|---|---|---|---|---|
| T01 | Interfaces physiques actives et bons liens | `show ip interface brief` (routeurs) ; état interfaces switch | À mesurer | `02-etat-interfaces.txt` |
| T02 | VLAN présents et ports d’accès associés | `show vlan brief` sur les commutateurs concernés ; confirmer le VLAN natif 999 s’il est prévu sur l’équipement | À mesurer | `03-vlans-ports.txt` |
| T03 | Trunks, VLAN autorisés et VLAN natif | `show interfaces trunk` ; comparer les deux extrémités de chaque trunk et confirmer le VLAN natif 999 s’il est configuré | À mesurer | `04-trunks.txt` |
| T04 | Le client atteint sa passerelle | Ping depuis au moins un client de chaque VLAN testé | À mesurer | `06-passerelles.txt` |
| T05 | Hôtes du même VLAN communiquent | Ping entre deux hôtes du même VLAN, si disponibles | À mesurer — indiquer si aucun second hôte n’existe | `07-meme-vlan.txt` |
| T06 | Routage inter-VLAN | Ping/test entre les VLAN qui doivent communiquer selon la maquette | À mesurer | `08-inter-vlan.txt` |
| T07 | DHCP LAN | Renouveler l’adresse du client ; vérifier lease/binding | À mesurer — indiquer où se trouve le serveur/pool | `09-dhcp-lan.txt` |
| T08 | R1-LYCEE obtient son adresse WAN via DHCP | Vérifier le bail côté R1-ISP et l’adresse de l’interface côté R1-LYCEE | À mesurer — consigner adresse/masque/durée (masquer si besoin) | `10-dhcp-wan.txt` |
| T09 | Route par défaut WAN | `show ip route` sur R1-LYCEE | À mesurer — préciser si reçue/configurée statiquement | `11-route-defaut.txt` |
| T10 | Génération de traduction NAT/PAT | Générer un trafic sortant puis `show ip nat translations` | À mesurer | `12-nat-translations.txt` |
| T11 | Statistiques NAT | `show ip nat statistics` avant/après trafic | À mesurer | `13-nat-statistics.txt` |
| T12 | Connectivité vers une cible externe de lab | Ping/connexion vers serveur externe derrière ISP | À mesurer — préciser la cible et le protocole | `14-cible-externe.txt` |
| T13 | Comportement de retour du trafic | Vérifier réponse du service distant et table NAT | À mesurer | `15-trafic-retour.txt` |
| T14 | Sécurité/ACL, si configurée | `show access-lists` et essais autorisé/refusé ; sinon noter N/A et la raison | À mesurer | `16-acl-flux.txt` ou note N/A |
| T15 | Sauvegarde de configuration | Vérifier la configuration de démarrage ou l’état de sauvegarde EVE-NG | À mesurer | `17-configuration-sauvegardee.txt` |

La vue d’ensemble EVE-NG, indépendante des tests CLI, est à enregistrer dans `evidence/01-topologie-eve-ng.png`. Une capture d’écran lisible peut remplacer un fichier texte si la sortie ne peut pas être copiée ; reprends alors le même nom de base avec l’extension `.png`.

## Fiche détaillée de résultat

Copie une fiche par test important :

```text
ID : T__
Date/heure :
Équipement(s) :
Source / destination :
Configuration ou hypothèse testée :
Commande / méthode exécutée :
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
6. Générer un nouveau trafic après avoir observé l’état des traductions.
7. Vérifier les traductions et compteurs NAT.
8. Vérifier que R1-ISP peut acheminer le trafic retour et que la cible externe répond.

Commandes potentiellement utiles selon IOS : `show ip interface brief`, `show ip route`, `show ip dhcp binding`, `show ip dhcp pool`, `show dhcp lease`, `show ip nat translations`, `show ip nat statistics`, `show access-lists`, `ping`, `traceroute`. Certaines commandes ne sont pas prises en charge par toutes les images. Note la commande alternative ou l’indisponibilité observée, plutôt que d’inventer une sortie.
