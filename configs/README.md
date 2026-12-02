# Modèles de configuration

Les fichiers `*.example.cfg` sont des **modèles d’exemple**, adaptés aux noms d’équipements, interfaces, adresses et fonctions visibles dans les preuves fournies. Ils ne constituent pas des exports complets ni des configurations vérifiées ligne à ligne sur chaque équipement. Le seul extrait de configuration réelle publié est [`../evidence/17-extrait-startup-config-R-LYCEE-nettoye.txt`](../evidence/17-extrait-startup-config-R-LYCEE-nettoye.txt), provenant d’une sortie `show startup-config` et strictement nettoyé ; il s’agit d’un extrait, pas d’un export complet.

## Avant publication ou réutilisation

- Comparer chaque commande avec l’équipement et la version IOS réellement utilisés.
- Adapter les interfaces, VLAN, adresses, règles ACL, pools DHCP et routes au lab cible.
- Retirer les mots de passe, secrets, hashes, noms d’utilisateur, clés privées, communautés SNMP, jetons et données d’accès.
- Ne jamais réutiliser dans une production les adresses TEST-NET de documentation ni ces exemples de laboratoire.
- N’inclure aucun fichier d’image Cisco, licence, clé d’activation ou disque virtuel.

Aucun secret réel ne doit être commité, même dans un dépôt privé. Dans un exemple, remplacer une valeur confidentielle par `CHANGE_ME` ou `SECRET_REMOVED` et indiquer clairement que le fichier est un exemple.
