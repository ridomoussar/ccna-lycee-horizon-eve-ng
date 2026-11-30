# Preuves du lab

Dépose ici uniquement des preuves produites par ta propre maquette. N’inclus ni mots de passe visibles, ni informations de compte, ni fichiers images Cisco.

## Captures recommandées

1. Topologie EVE‑NG ouverte avec les noms des nœuds et liaisons visibles.
2. `show vlan brief` et `show interfaces trunk` pour démontrer la segmentation.
3. `show ip interface brief` montrant les interfaces configurées.
4. Bail DHCP WAN vu côté R1-ISP, et interface WAN de R1-LYCEE avec l’adresse obtenue.
5. `show ip route` pour la route par défaut.
6. Ping client → passerelle et un test inter-VLAN pertinent.
7. `show ip nat translations` après une tentative de connexion vers la cible de test.
8. `show ip nat statistics` avant/après trafic.
9. Si ACL : sortie `show access-lists` et preuve d’un flux autorisé puis refusé.

Nomme les fichiers clairement, par exemple `01-eve-topology.png`, `02-vlan-trunk.txt`, `03-wan-dhcp.txt`, `04-nat-test.txt`. Ajoute une courte légende et une date pour chaque preuve. Les résultats doivent être lisibles et provenir du lab réel.
