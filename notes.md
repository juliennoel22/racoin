## Première étape - L'analyse
- [ ] Trouver le ou les langages utilisés
    - php, js, html, css (sql)
- [ ] Trouver le ou les framework principaux utilisés
    - scss, bootstrap, slim, twig, jquery
- [ ] Trouvez le but général de l'application
    - Création et gestion d'annonces payantes
- [ ] Faire une première estimation de ce qu'il faut pour faire marcher l'application (prendre des notes)
    - lancer le docker-compose
    - 

## Deuxième étape - La prise en main
- [ ] Faire marcher l'application
- [ ] Créer un mode d'emploi pour faire marcher l'application (un docker-compose par exemple ?)
- [ ] Trouver les dépendances non maintenu (les trouver et les noter, pas les modifier !)

## Troisième étape - La maintenance
- [ ] Notez dans une TODO list les améliorations que vous avez en tête
- [ ] Pour chaque idée, essayer de noter sur 10 le temps de la modification, et l'impact de la modification (2 notes donc)

## Quatrième étape - Vous êtes si rapide ?
- [ ] Mettre à jour les versions de langages et de framework
- [ ] Faire les changements réalisable dans le temps du TD ; en fonction de la priorité et du temps que vous avez noté
- [ ] Faire une liste des améliorations que vous avez faites


## Problèmes 
- certaines reperrtoires sont push dans le repo alors qu'ils n'ont pas lieu d'être 
    - .sass-cache
    - 
- le composer install doit se faire dans le conteneur php, pas sur la machine hôte
    - il faut donc lancer la commande `docker compose run --rm php composer install`
        - Mais on a un problème, les versions des dépendances sont trop vieilles et bloquées par l'audit de sécurité de Composer.
        - **Résolution** : Ajout de `"audit": {"block-insecure": false}` dans la section `config` de `composer.json` pour permettre l'installation des dépendances héritées malgré les avis de sécurité (conformément à l'exercice qui demande de ne pas les modifier pour le moment).
    - il faut aussi lancer un `composer update` pour mettre à jour les dépendances
        - `docker compose run --rm php composer update`
- Problème de droits sur le cache de Composer :
    - `Cannot create cache directory /.composer/cache/...`
    - **Résolution** : Ajout de la variable d'environnement `COMPOSER_HOME=/tmp` dans le `docker-compose.yml`.
- Avertissement `version` obsolète dans `docker-compose.yml` :
    - **Résolution** : Suppression de la ligne `version: '3.8'`.
- Erreur de connexion à la base de données (`config.ini` manquant ou vide) :
    - **Observation** : L'application utilise Eloquent et cherche ses paramètres dans `config/config.ini`. Le `docker-compose.yml` initial n'incluait pas de service de base de données.
    - **Résolution** : 
        1. Ajout d'un service `db` (MariaDB 10.5) dans `docker-compose.yml`.
        2. Initialisation automatique de la base via le montage des fichiers `.sql` dans `/docker-entrypoint-initdb.d/`.
        3. Correction de `bdd.sql` : il manquait la définition de la table `sous_categorie` alors qu'elle est utilisée dans `insert.sql` et par les modèles.
        4. Création et remplissage de `config/config.ini` avec les identifiants configurés dans Docker.
- Exposition de fichiers sensibles via le serveur web :
    - **Observation** : Par défaut, tous les fichiers (incluant `config/config.ini`, `.git`, `.sql`, etc.) étaient accessibles publiquement.
    - **Résolution** : Mise en place d'une structure professionnelle avec un dossier `public/`.
        1. Création du dossier `public/` et déplacement de l'index (`index.php`), du `.htaccess` et des ressources statiques (`img/`, `js/`, `stylesheets/`, `font/`).
        2. Mise à jour de `public/index.php` pour pointer vers les dossiers parents (`../vendor/`, `../template/`).
        3. Mise à jour de `db/connection.php` pour localiser `config/config.ini` de manière absolue via `__DIR__`.
        4. Configuration du serveur PHP dans `docker-compose.yml` pour utiliser `public/` comme racine du document (`-t public`).
    - **Bénéfice** : Seuls les fichiers du dossier `public/` sont accessibles par les utilisateurs. Le code source, la configuration et les dépendances sont isolés et protégés.
