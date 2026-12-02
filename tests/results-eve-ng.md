# Résultats observés dans EVE-NG — Lycée Horizon

## Périmètre et versions des preuves

Cette synthèse s’appuie sur la capture EVE-NG, les sorties CLI/VPCS, la sortie corrigée des VLAN fournie ensuite et les précisions de l’auteur. Le scénario est un **lab fictif**. Les plages `198.51.100.0/24` et `203.0.113.0/24` sont réservées à la documentation (TEST-NET), pas des adresses Internet réelles. Les données d’authentification, Client-ID et MAC présents dans certains fichiers source ont été retirés avant publication.

Le relevé VLAN corrigé `03-vlans-ports.txt` remplace l’ancien état où `SW-EDU` ne listait que les VLAN 20/30. La sortie initiale `04-trunks.txt` n’a pas été remplacée par une nouvelle capture de `show interfaces trunk` ; ses listes « active » sur `SW-EDU` reflètent donc un état qui ne concorde plus avec l’inventaire corrigé. Il faut refaire cette commande pour documenter le trunk courant. Les preuves n’ont pas d’horodatage uniforme ; ne pas déduire une chronologie précise des seuls noms de fichiers.

## Topologie et adressage

La capture originale EVE-NG montre `R-LYCEE`, `R-ISP`, `SW-CORE`, `SW-ADM`, `SW-EDU`, `SVR-EDU` (`10.10.40.10/24`) et un serveur externe simulé (`203.0.113.100`). L’interface WAN est `R-LYCEE Ethernet0/1` (`198.51.100.2/24`), face à `R-ISP Ethernet0/0` (`198.51.100.1/24`). Le côté externe du routeur ISP est `203.0.113.1`.

Les passerelles sont `10.10.10.1/24` (VLAN 10), `10.10.20.1/24` (VLAN 20), `10.10.30.1/23` (VLAN 30), `10.10.40.1/24` (VLAN 40) et `10.10.99.1/24` (VLAN 99). Les VLAN 10/20/30/40/99/999 sont tous listés sur `SW-CORE`, `SW-ADM` et `SW-EDU` dans la sortie corrigée. Sur `SW-EDU`, les ports d’accès visibles incluent `Et0/1` en VLAN 20, ainsi que `Et0/2` et `Et1/0` en VLAN 30.

L’illustration du README et de la documentation utilise maintenant la capture EVE-NG originale **sans retouche**, à la place du diagramme Mermaid comme vue de topologie courante. L’ancienne source Mermaid reste archivée séparément et n’est pas la source de l’image actuelle.

## Résultats réussis (dans le périmètre testé)

- **T02 — inventaire VLAN :** la sortie corrigée confirme les VLAN 10/20/30/40/99/999 sur les trois commutateurs et montre les ports d’accès reportés ci-dessus.
- **T04/T05 — connectivité LAN :** cinq réponses ICMP vers les passerelles des VLAN 10/20/30 ; cinq réponses entre deux postes du VLAN 30.
- **T06 — flux Administration → Enseignement :** le ping VLAN 10 → VLAN 20 (`Supervisor` → `Teacher-A`, `10.10.20.51`) réussit 5/5 dans la sortie fournie et l’auteur confirme ce résultat. Le ping Élèves → Administration (VLAN 30 → VLAN 10) est bloqué (5 réponses « administratively prohibited »).
- **T07/T08 — DHCP :** baux LAN visibles sur `R-LYCEE` pour VLAN 10/20/30, avec paramètres clients concordants ; bail WAN de `R-LYCEE`, `198.51.100.2/24`, serveur/passerelle `198.51.100.1`, état `Bound`, durée 86400 secondes.
- **T09 — route par défaut :** `S* 0.0.0.0/0` via `198.51.100.1` sur `Ethernet0/1`. `S*` indique une route statique configurée, non une route apprise dynamiquement du DHCP.
- **T10/T11 — NAT/PAT :** cinq traductions ICMP de `10.10.30.51` à `198.51.100.2` vers `203.0.113.100`. Après trafic : 20 hits, 0 miss et pic de cinq traductions.
- **T12 — cible externe :** cinq réponses ICMP de `203.0.113.100` à Student-A. Cela prouve le ping de la cible de laboratoire, pas un accès Internet général.
- **T16 — STP :** `show spanning-tree int e0/3` sur `SW-EDU` rapporte `Altn BLK` pour les VLAN 10/20/30/40/99/999. Dans la topologie en triangle (liens entre `SW-CORE`, `SW-ADM` et `SW-EDU`), un port alternatif bloqué est le comportement attendu pour éviter une boucle de niveau 2. Le fait que ce trunk ne transporte pas de VLAN en forwarding n’indique donc pas, à lui seul, une panne.

## Résultats partiels et couverture à compléter

- **T01 — interfaces :** les interfaces utiles des routeurs sont généralement actives. `R-LYCEE Ethernet0/0.999` est `deleted/down` ; si VLAN 999 est seulement natif de couche 2 et sans passerelle, cette ligne ne signifie pas à elle seule un échec. L’état de toutes les liaisons n’est pas contrôlé indépendamment.
- **T03 — état courant des trunks :** l’ancienne sortie `04` annonce les trunks, le natif 999 et les VLAN autorisés, mais ne liste que 20/30 comme VLAN actifs sur `SW-EDU`. La sortie corrigée `03` montre désormais les six VLAN et STP pour ces VLAN sur `Et0/3`. Un nouveau `show interfaces trunk` est requis pour confirmer les listes actives courantes.
- **T06/T14 — accès élèves → enseignement :** l’auteur indique que les élèves doivent communiquer avec les enseignants du VLAN 20. Le fichier de configuration montre une règle finale `permit ip 10.10.30.0 0.0.1.255 any`, qui autorise ce flux, mais aussi d’autres destinations non explicitement refusées. Aucun ping direct VLAN 30 → `Teacher-A` VLAN 20 n’est encore fourni ; il reste à le tester. Toute revue/réduction ACL doit conserver cet accès requis.
- **T13 — retour :** les réponses au ping T12 et les traductions T10 étayent le retour ICMP. Le fichier source « trafic retour » est une note, pas une sortie indépendante ni une capture de paquets.

## Non prouvé

- **T15 — sauvegarde persistante :** le fichier source intitulé « configuration sauvegardée » est une sortie `show running-config` contenant des données d’authentification (expurgées dans le dépôt). Elle ne prouve ni `startup-config` ni l’état de sauvegarde EVE-NG. Une preuve distincte est nécessaire.
- Les flux vers/depuis VLAN 99, les autres destinations de l’ACL et les services applicatifs (DNS, HTTP, SSH, etc.) ne sont pas tous couverts ; les tests de connectivité montrés sont principalement ICMP.

## Références

La capture originale est [`../evidence/01-topologie-eve-ng.png`](../evidence/01-topologie-eve-ng.png). Les statuts par test figurent dans la [matrice T01–T16](validation.md). L’extrait public de configuration est [nettoyé et partiel](../evidence/17-extrait-running-config-R-LYCEE-nettoye.txt) ; il n’est ni un export complet ni une preuve de sauvegarde.
