# Architecture — Lycée Horizon

## Contexte et périmètre

Le Lycée Horizon est un scénario pédagogique fictif : un campus composé d’un bâtiment administratif et d’un bâtiment pédagogique. La conception proposée segmente les usages en VLAN et utilise `R1-LYCEE` comme passerelle inter-VLAN et sortie WAN. `R1-ISP` simule le fournisseur d’accès, attribue une adresse WAN par DHCP et relie le lab à un réseau externe de test.

La topologie et le plan d’adressage ci-dessous décrivent le scénario. Les interfaces, les versions d’images et les résultats doivent être ajustés aux valeurs réellement observées dans EVE-NG.

## Topologie logique

![Topologie du réseau du lycée Horizon](../images/topologie-lycee-horizon.png)

La source Mermaid modifiable est [`../images/topologie-lycee-horizon.mmd`](../images/topologie-lycee-horizon.mmd).

## Segmentation et adressage du scénario

| Segment | Fonction | Sous-réseau proposé | Passerelle proposée |
|---|---|---|---|
| VLAN 10 | Administration | `10.10.10.0/24` | `10.10.10.1` |
| VLAN 20 | Personnel | `10.10.20.0/24` | `10.10.20.1` |
| VLAN 30 | Élèves | `10.10.30.0/23` | `10.10.30.1` |
| VLAN 40 | Serveurs | `10.10.40.0/24` | `10.10.40.1` |
| VLAN 99 | Gestion réseau | `10.10.99.0/24` | `10.10.99.1` |
| VLAN 999 | Natif | `n/d` | `n/d` |
| WAN de laboratoire | Bail DHCP de `R1-ISP` vers `R1-LYCEE` | `198.51.100.0/24` | `198.51.100.1` côté ISP |
| Réseau externe simulé | Destination de test derrière `R1-ISP` | `203.0.113.0/24` | `203.0.113.1` côté ISP |

Les sous-réseaux WAN et externes utilisent des plages TEST-NET réservées aux exemples et à la documentation. Ils ne désignent pas des adresses Internet réelles.

## Rôles des équipements

- **R1-LYCEE :** sous-interfaces 802.1Q pour le routage inter-VLAN, NAT/PAT côté campus et client DHCP sur l’interface WAN.
- **R1-ISP :** interface WAN de laboratoire et pool DHCP pour `R1-LYCEE` ; interface distincte vers le réseau externe simulé.
- **SW-CORE-A :** distribution entre routeur, bâtiments et réseau de serveurs ; racine STP visée dans le scénario.
- **SW-ADM / SW-PED :** commutateurs d’accès des deux bâtiments.
- **VPCS / serveur de test :** clients de validation et destination de trafic simulée.

Les ports physiques ou virtuels précis et les images utilisées ne sont pas fournis dans la documentation source ; il faut les relever dans la maquette avant de publier des exports exacts.

## Chemin du trafic

1. Un poste reçoit une adresse dans le sous-réseau de son VLAN et utilise la passerelle correspondante.
2. Le trunk 802.1Q transporte les VLAN entre les commutateurs et `R1-LYCEE`.
3. Pour atteindre un autre VLAN, le poste envoie le trafic à `R1-LYCEE`, qui assure le routage inter-VLAN.
4. Pour une destination externe du lab, `R1-LYCEE` envoie le trafic vers `R1-ISP`. Le NAT/PAT traduit les sources du campus vers l’adresse WAN obtenue par DHCP.
5. `R1-ISP` achemine le trafic vers le serveur du réseau `203.0.113.0/24`. Un test de bout en bout doit confirmer la réponse et la création d’une entrée de traduction.

## Services, filtrage et points à confirmer

- Le DHCP WAN entre `R1-ISP` et `R1-LYCEE` est prévu par le scénario et documenté dans les modèles de configuration.
- Le DHCP des postes LAN est distinct du DHCP WAN ; l’emplacement du serveur et les pools LAN doivent être confirmés sur la maquette.
- Le NAT/PAT est documenté comme ajouté sur `R1-LYCEE`, mais le type, la règle réellement exécutée et les tests associés doivent être consignés.
- Les ACL de segmentation sont un objectif de conception. Ne pas les annoncer comme actives tant que les règles et tests permis/refusés n’ont pas été capturés.
- La route par défaut après attribution DHCP doit être vérifiée avec la version IOS utilisée.

## Limites techniques

Les images disponibles dans EVE-NG ne prennent pas toutes en charge les mêmes commandes. Adapter les noms d’interfaces, les fonctions de commutation et la syntaxe IOS aux images installées. Ce document décrit une maquette de niveau CCNA et ne constitue pas une architecture de production.
