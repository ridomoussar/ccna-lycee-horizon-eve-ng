# Configurations

Ce répertoire doit contenir des configurations **nettoyées et vérifiées**. Les fichiers `*.example.cfg` sont des exemples génériques inspirés du plan proposé ; ils ne sont pas les exports de ta maquette et ne doivent pas être présentés comme tels.

## Avant publication

- Exporter les configurations de chaque équipement après vérification (`show running-config`).
- Comparer l’export à l’état réellement testé dans EVE‑NG.
- Retirer les mots de passe, clés privées, identifiants, adresses personnelles et commentaires sensibles.
- Remplacer les secrets par des valeurs fictives et indiquer `! SECRET_REMOVED`.
- Ne publier aucun fichier d’image Cisco, licence, clé d’activation ou disque virtuel. Publier seulement les noms/version des images utilisées si approprié.
- Garder les exemples génériques sous `*.example.cfg`; nommer les exports nettoyés, par exemple `R1-LYCEE.sanitized.cfg`.

## Comment présenter les secrets

Ne mets pas de vrais secrets dans Git, même dans un dépôt privé. Les exemples utilisent `CHANGE_ME` ou `SECRET_REMOVED`. Dans le README, précise que les valeurs ont été expurgées.
