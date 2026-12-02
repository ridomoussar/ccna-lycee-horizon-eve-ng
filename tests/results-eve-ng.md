# Résultats observés dans EVE-NG — Lycée Horizon

## Périmètre et versions des preuves

Cette synthèse s’appuie sur la capture EVE-NG, les sorties CLI/VPCS corrigées et les précisions de l’auteur. Le scénario est un **lab fictif**. Les plages `198.51.100.0/24` et `203.0.113.0/24` sont réservées à la documentation (TEST-NET), pas des adresses Internet réelles. Les données d’authentification, Client-ID et MAC présents dans certains fichiers source ont été retirés avant publication.

Les sorties actualisées `02-etat-interfaces.txt`, `04-trunks.txt` et `16-acl-flux.txt` corrigent les états incomplets précédemment décrits. Le nouveau fichier `17` provient de `show startup-config`; seul un extrait réseau strictement nettoyé est publié. Les preuves n’ont pas d’horodatage uniforme : ne pas déduire une chronologie précise des seuls noms de fichiers.

Les objectifs concernent la segmentation et la connectivité réseau, DHCP, NAT/PAT, STP et ACL. Les services HTTP et DNS ne sont pas des objectifs du projet et ne constituent pas des tests manquants.

## Topologie et adressage

La capture originale EVE-NG montre `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, `SVR-EDU` (`10.10.40.10/24`) et un serveur externe simulé (`203.0.113.100`). L’interface WAN est `R-LYCEE Ethernet0/1` (`198.51.100.2/24`), face à `R-ISP Ethernet0/0` (`198.51.100.1/24`). Le côté externe du routeur ISP est `203.0.113.1`.

Les passerelles sont `10.10.10.1/24` (VLAN 10), `10.10.20.1/24` (VLAN 20), `10.10.30.1/23` (VLAN 30), `10.10.40.1/24` (VLAN 40) et `10.10.99.1/24` (VLAN 99). Les VLAN 10/20/30/40/99/999 sont listés sur `SW-CORE`, `SW-ADM` et `SW-EDU`. Sur `SW-EDU`, les ports d’accès documentés incluent `Et0/1` en VLAN 20, ainsi que `Et0/2` et `Et1/0` en VLAN 30.

L’illustration du README et de la documentation utilise la capture EVE-NG originale **sans retouche**, à la place du diagramme Mermaid comme vue de topologie courante. L’ancienne source Mermaid reste archivée séparément et n’est pas la source de l’image actuelle.

## Résultats réussis (dans le périmètre testé)

- **T01 — interfaces :** les interfaces LAN/WAN utilisées et affichées sont `up/up`; `R-LYCEE Ethernet0/0.999` est maintenant `up/up`. Les interfaces routeur `Ethernet0/2` et `Ethernet0/3` sont administrativement arrêtées, sans indication qu’elles portent un lien requis.
- **T02 — inventaire VLAN :** VLAN 10/20/30/40/99/999 visibles sur les trois commutateurs ; ports d’accès reportés dans la preuve corrigée.
- **T03 — trunks :** natif 999 et VLAN 10/20/30/40/99/999 autorisés et actifs sur les trunks relevés. Sur `SW-EDU Et0/3`, aucun VLAN n’est en forwarding STP parce que le port est `Altn/BLK` sur ces VLAN : c’est le chemin redondant bloqué, pas un trunk défaillant.
- **T04/T05 — connectivité LAN :** cinq réponses ICMP vers les passerelles des VLAN 10/20/30 ; cinq réponses entre deux postes du VLAN 30.
- **T06 — routage inter-VLAN :** VLAN 10 → VLAN 20 (`Supervisor` → `Teacher-A`, `10.10.20.51`) répond 5/5 ; VLAN 30 → VLAN 20 (`Student-A` → `Teacher-A`) répond également 5/5. VLAN 30 → VLAN 10 est refusé avec cinq réponses ICMP « administratively prohibited ».
- **T07/T08 — DHCP :** baux LAN visibles sur `R-LYCEE` pour VLAN 10/20/30, paramètres clients concordants ; bail WAN de `R-LYCEE`, `198.51.100.2/24`, serveur/passerelle `198.51.100.1`, état `Bound`, durée 86400 secondes.
- **T09 — route par défaut :** `S* 0.0.0.0/0` via `198.51.100.1` sur `Ethernet0/1`. `S*` indique une route statique configurée, non une route apprise dynamiquement du DHCP.
- **T10/T11 — NAT/PAT :** cinq traductions ICMP de `10.10.30.51` à `198.51.100.2` vers `203.0.113.100`. Après trafic : 20 hits, 0 miss et pic de cinq traductions.
- **T12/T13 — cible et retour ICMP :** Student-A reçoit cinq réponses ICMP de `203.0.113.100`. Cela démontre le retour jusqu’au client pour cet échange ; la cible est simulée dans le lab, pas Internet.
- **T14 — ACL, flux testés :** VLAN 30 → VLAN 10 est refusé ; VLAN 30 → VLAN 20 (enseignant), VLAN 40 (serveur) et la cible externe répondent tous 5/5. Les compteurs ACL montrent notamment cinq correspondances sur les autorisations VLAN 20/40.
- **T15 — configuration persistante du routeur :** une sortie `show startup-config` a été fournie. L’extrait nettoyé publié montre la configuration réseau enregistrée, y compris l’ACL mise à jour ; les secrets et lignes d’authentification ne sont pas publiés.
- **T16 — STP :** `show spanning-tree int e0/3` sur `SW-EDU` rapporte `Altn BLK` pour VLAN 10/20/30/40/99/999. Dans la topologie en triangle, ce blocage d’un port alternatif est attendu pour éviter une boucle de niveau 2.

## Limites et précisions de lecture

- **ACL / moindre privilège :** la liste `STUDENTS-IN` refuse explicitement VLAN 10 et VLAN 99, autorise VLAN 40 et VLAN 20, puis comporte `permit ip ... any`. Cette dernière règle permet la sortie vers la cible externe, mais aussi toute destination non explicitement refusée. Pour restreindre strictement les autres réseaux internes, il faudrait ajouter les refus ciblés avant cette autorisation générale. Le compteur de refus VLAN 99 est visible, mais aucun ping de destination VLAN 99 n’est inclus.
- **Corrélation NAT du même essai :** le ping externe 5/5 est dans `16-acl-flux.txt`; la table NAT publiée montre la traduction du même client et de la même cible, mais n’a pas été capturée immédiatement après ce nouveau ping. Pour une corrélation stricte, refaire le ping puis lancer tout de suite `show ip nat translations` sur `R-LYCEE`. `show ip nat statistics` est facultatif.
- **Portée de la sauvegarde :** `show startup-config` prouve qu’une configuration de démarrage est présente sur le routeur. L’extrait public est partiel et expurgé ; il ne prouve pas à lui seul que le fichier de projet EVE-NG a lui aussi été sauvegardé.
- Les services HTTP et DNS sont hors périmètre ; aucune preuve de test de ces services n’est attendue.

## Références

La capture originale est [`../evidence/01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). Les statuts par test figurent dans la [matrice T01–T16](validation.md). L’extrait public de configuration startup est [nettoyé et partiel](../evidence/17-extrait-startup-config-R-LYCEE-nettoye.txt) ; il ne s’agit pas d’un export complet.
