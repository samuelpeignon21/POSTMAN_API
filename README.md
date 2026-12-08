# POSTMAN_API

Collections et environnements Postman pour l'API Teepee.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `collections/Teepee - Demarrage API.postman_collection.json` | Requêtes de départ : token, lecture d'un formulaire, lecture d'un enregistrement, lecture avec relations |
| `environments/Teepee.postman_environment.json` | Variables (adresse, routes, nom du formulaire, date de départ). Aucun secret. |

## Importer dans Postman

1. Postman > **Import** > sélectionner les deux fichiers JSON.
2. Sélectionner l'environnement **Teepee** en haut à droite.
3. Remplacer les trois `A_COMPLETER_DEPUIS_SWAGGER` par les chemins exacts du Swagger Teepee.
4. Saisir `client_id` et `client_secret` (Teepee > Configuration API) **uniquement dans la colonne « valeur actuelle »**.
5. Lancer la requête 1, puis la requête 2.

## Requêtes

1. **Obtenir le token** : POST avec client ID et secret. Le script enregistre le token dans l'environnement (valable 1 h).
2. **Lire un formulaire depuis une date** (`object data`) : GET avec `lastDate`. Les données vont de cette date jusqu'à maintenant.
3. **Lire un seul enregistrement** : GET avec un object ID.
4. **Lire avec les relations** (`object data with relation`) : POST qui ne crée rien ; le body décrit les relations voulues. Le body fourni est un modèle à remplacer par l'exemple du Swagger.

## Points d'attention sur l'API Teepee

- Toute requête qui dépasse **3 minutes** est coupée et ne renvoie rien : toujours filtrer avec `lastDate` ou un object ID.
- `lastDate` n'a pas de date de fin : on récupère toujours jusqu'à maintenant.
- Les composants vides n'apparaissent pas dans les réponses.
- `object data` renvoie des relations vides : utiliser la requête 4.
- Le nom du formulaire et celui des relations sont leurs **noms techniques**, pas les noms affichés.

## Sécurité

Ce dépôt est **public**. Ne jamais y versionner de client ID, de secret ou de token :

- les variables secrètes de l'environnement exporté sont vides ;
- avant tout export depuis Postman, vérifier que ces valeurs sont vides ;
- les fichiers `*.local.json` et `*.secret.json` sont ignorés par Git.
