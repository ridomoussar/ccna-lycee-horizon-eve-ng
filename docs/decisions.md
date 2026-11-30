# Décisions et état du lab

Ce fichier distingue les éléments décrits dans le scénario des comportements qui restent à confirmer dans EVE-NG.

## Décisions de conception

| Sujet | Choix du scénario | État à démontrer |
|---|---|---|
| Organisation | Lycée fictif à deux bâtiments | Périmètre pédagogique |
| Segmentation | VLAN 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 SERVERS, 99 MANAGEMENT | Vérifier VLAN et ports sur les switches |
| Routage inter-VLAN | Router-on-a-stick sur `R1-LYCEE` | Tester chaque passerelle et les flux entre VLAN |
| Trunks | 802.1Q entre le routeur, le cœur et les switches d’accès | Vérifier VLAN autorisés et état des trunks |
| DHCP WAN | `R1-ISP` attribue l’adresse WAN de `R1-LYCEE` dans `198.51.100.0/24` | Relever le bail et la route installée |
| DHCP LAN | Non déterminé dans les éléments livrés | Identifier les pools locaux ou le serveur relais |
| NAT/PAT | Fonction NAT ajoutée à `R1-LYCEE` selon les notes du projet | Confirmer le type et tester la traduction |
| Filtrage inter-VLAN | ACL prévues comme axe de segmentation | Documenter règles exactes et flux autorisés/refusés |
| Sortie externe | ISP et serveur de test simulés dans EVE-NG | Vérifier l’aller-retour et conserver une preuve |
| Images / interfaces | Dépendent de l’installation EVE-NG de l’auteur | Renseigner les modèles et ports réellement utilisés |

## État d’implémentation communiqué

Les configurations initiales de la maquette, l’ajout de NAT sur `R1-LYCEE` et le service DHCP WAN de `R1-ISP` sont déclarés réalisés. Le dépôt ne contient pas encore de sorties de tests ou de captures permettant de confirmer le fonctionnement bout en bout. Les fichiers `*.example.cfg` restent des exemples génériques.

## Historique des validations

Aucune date de validation ni aucun résultat de test n’a été fourni dans le starter. Ajouter une entrée après chaque test réel, en indiquant la commande, l’équipement, le résultat et la preuve correspondante. Ne pas remplacer les échecs par le résultat attendu.
