# Captures et preuves du lab

Cette checklist indique **quoi recueillir** pour documenter la maquette réelle. Elle ne signifie pas que les tests ont été exécutés ou réussis : les résultats restent « À mesurer » dans [`../tests/validation.md`](../tests/validation.md) jusqu’à l’ajout d’une preuve issue du lab.

## Capture visuelle indispensable

- [ ] **`01-topologie-eve-ng.png` — Vue d’ensemble du lab dans EVE-NG.** Fais une capture du canevas entier avec les noms des équipements et les liaisons lisibles. Si le canevas est trop large, ajoute `01a-topologie-batiment-administratif.png` et `01b-topologie-batiment-pedagogique.png` en complément, sans remplacer la vue d’ensemble. Montre l’état des nœuds si cela aide à comprendre le lab, mais ne laisse pas entendre qu’un état « démarré » prouve la connectivité.

## Résultats à recueillir pour les tests

Les captures de console ne sont pas obligatoires si tu peux copier la sortie dans un fichier `.txt` : **un texte lisible est préférable à une capture floue ou tronquée**. Garde la commande, le nom de l’équipement, les valeurs pertinentes et le résultat exact. Si tu choisis des captures d’écran, reprends le même nom de fichier avec l’extension `.png`.

| ID | Fichier attendu | Ce qu’il faut montrer |
|---|---|---|
| T01 | `02-etat-interfaces.txt` | `show ip interface brief` sur `R1-LYCEE` et `R1-ISP` ; état des interfaces des commutateurs (par exemple `show interfaces status` si la commande existe sur l’image utilisée). Signale les interfaces down et leur rôle au lieu de les masquer. |
| T02 | `03-vlans-ports.txt` | `show vlan brief` sur `SW-CORE-A`, `SW-ADM` et `SW-PED` ; VLAN présents et ports d’accès associés, dont le VLAN natif 999 s’il est prévu sur l’équipement. |
| T03 | `04-trunks.txt` | `show interfaces trunk` sur les commutateurs concernés ; trunks actifs, VLAN autorisés et VLAN natif (999 si cette valeur est configurée). Vérifie que les deux extrémités d’un trunk concordent. |
| — | `05-adressage-clients.txt` | Adresse IP, masque, passerelle et VLAN de chaque client utilisé dans les essais ; commande d’affichage selon le type de client (VPCS, Linux ou autre). Cette fiche aide à interpréter les pings. |
| T04 | `06-passerelles.txt` | Depuis au moins un client de chaque VLAN testé, ping vers sa passerelle ; indique source, destination, nombre de réponses et pertes. |
| T05 | `07-meme-vlan.txt` | Ping entre deux hôtes du même VLAN, si deux hôtes sont disponibles. Sinon, note « non testé » et pourquoi. |
| T06 | `08-inter-vlan.txt` | Pings ou tests applicatifs entre les VLAN qui doivent communiquer selon ta maquette ; indique chaque source, destination et résultat. Si une communication est volontairement bloquée, note la règle attendue. |
| T07 | `09-dhcp-lan.txt` | Adresse reçue par un client LAN et, si disponible, bail/pool côté serveur DHCP. Précise où se trouve ce serveur et le VLAN concerné. Si le DHCP LAN n’est pas configuré, dis-le explicitement. |
| T08 | `10-dhcp-wan.txt` | Bail attribué à `R1-LYCEE` : `show ip dhcp binding` sur `R1-ISP` et état/adresse de l’interface WAN sur `R1-LYCEE` (`show ip interface brief` ; `show dhcp lease` si l’image le prend en charge). |
| T09 | `11-route-defaut.txt` | `show ip route` sur `R1-LYCEE`, avec la route par défaut et son origine si elle est identifiable (DHCP ou configuration statique). |
| T10 | `12-nat-translations.txt` | Génère d’abord un trafic sortant depuis un client, puis recueille `show ip nat translations` sur `R1-LYCEE`. Inclue l’adresse source du client, la cible et l’heure du test. |
| T11 | `13-nat-statistics.txt` | `show ip nat statistics` avant et après le trafic de test, ou deux relevés clairement identifiés. N’efface pas les compteurs uniquement pour produire une capture. |
| T12 | `14-cible-externe.txt` | Test vers le serveur de test derrière `R1-ISP` : ping ou test de service réellement utilisé. Indique l’adresse de la cible, le protocole et le résultat exact. |
| T13 | `15-trafic-retour.txt` | Résultat observé du trafic de retour, avec la table NAT ou les sorties utiles. Ne déduis pas le retour d’une simple entrée de configuration. |
| T14 | `16-acl-flux.txt` | Seulement si une ACL est configurée : `show access-lists` et un essai autorisé ainsi qu’un essai qui doit être refusé. Si aucune ACL n’est configurée, note « N/A — aucune ACL dans la maquette » dans le tableau de validation. |
| T15 | `17-configuration-sauvegardee.txt` | Preuve que la configuration est sauvegardée (par exemple état de sauvegarde EVE-NG ou extrait pertinent de la configuration de démarrage). Ne publie jamais un `show startup-config` complet sans l’avoir nettoyé. |

Les noms de fichiers servent de repères ; ajoute la date au contenu. Pour plusieurs essais du même test, conserve des noms distincts, par exemple `12-nat-translations-2026-11-30.txt`.

## Comment faire les captures

1. Ouvre la console du bon équipement dans EVE-NG et vérifie le nom affiché avant de lancer la commande.
2. Pour un résultat CLI, copie la sortie texte complète, avec la commande et le prompt si possible. Si une capture d’écran est nécessaire, garde la commande et assez de contexte à l’écran pour identifier l’équipement ; assure-toi que le texte est lisible.
3. Pour les tests de connectivité, consigne aussi la source, la cible, le protocole, la date et le nombre de paquets envoyés/reçus. Conserve les échecs et les pertes : ils font partie du diagnostic.
4. Ajoute un court commentaire quand une commande n’est pas disponible sur l’image IOS utilisée ou quand un élément est absent de la maquette.
5. N’inscris « réussi » dans `tests/validation.md` qu’après observation du résultat et ajout du fichier de preuve correspondant.

## Sécurité avant publication

- Masque les mots de passe, secrets, hash de secret, noms d’utilisateur, communautés SNMP, clés SSH, clés prépartagées, jetons, identifiants de compte et URL de session EVE-NG.
- Ne publie pas d’adresses IP publiques personnelles ou d’informations d’accès à ton serveur. Remplace-les par des exemples de documentation si elles ne sont pas nécessaires.
- N’ajoute pas de fichiers de lab `.unl`, d’images IOS/Cisco, de licences, d’images de machines virtuelles ni de configuration complète non nettoyée.
- Vérifie chaque fichier avant `git add` et `git push`. Les preuves doivent provenir de ta propre maquette et ne doivent pas divulguer d’informations privées.
