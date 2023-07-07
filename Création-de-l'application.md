## Description de l'application (énoncé)

Tiré de l'énoncé du labo 2:

La compagnie Oxygène Software développe une solution logicielle, appelée Oxygène CS, qui permet le
contrôle d’un système CVC/HVAC (heating, ventilation, air-conditioning). Le 
contrôleur Oxygène CS se connecte à deux types de composants externes : un ensemble de senseurs
qui fournissent diverses données, par exemple la température ambiante, et un système HVAC qui
contient les équipements mécaniques permettant de chauffer, climatiser, ou ventiler une pièce. Le
contrôleur reçoit la valeur des températures ambiantes (des senseurs) et envoie des commandes de
contrôle au système HVAC pour maintenir la température de la pièce à une température désirée.

## Description additionelle (notre description)



Notre repo et projet sont documentés sur GitHub, et toutes les tâches qui y sont associées sont suivies à l’aide d’un KANBAN. L’environnement GitHub est configuré pour réduire à un minimum l’effort manuel (automatisation de processus, utilisation de templates) et pour maximiser la visibilité des éléments du projet.

L’application web que nous avons créée est conteneurisée avec Docker. Celle-ci comporte les éléments suivants:

- code légué en python
- tests unitaires pour tester le bon fonctionnement des secrets et variables d'envrionnement
- Dockerfile et Docker-compose pour gérer les déploiements locaux et les déploiements automatiques sur Docker Hub
- fichier de configuration CircleCI (intégration continue)
- fichier de configuration pre-commit (hooks)
- pipfile (utilisation de pipenv pour les dépendances)

Les éléments suivants nous permettent d'implémenter des fonctionnalités et des fix sur un docker local tout en s'assurant du déploiement automatique lié à la branche main. Les hooks permettent de s'assurer de la qualité du code et de l'acceptation des tests unitaires.

Notre environnement de développement est configuré et créé automatiquement à l’aide d’un Dockerfile et d’un DockerCompose.yaml

## Déploiement local - build

1. Cloner le repo sur votre poste de travail

2. Pour pouvoir faire rouler l'application, il faut avoir installé Docker sur son poste de travail.

- [Installer Docker](https://docs.docker.com/engine/install/)

3. Il faut aussi importer les images liées à la BD (pgadmin et postgres) pusiqu'elles sont créées à partir d'un autre repositoire

- docker pull samkryszto/postgres
- docker pull samkryszto/pgadmin

4. Pour lancer l'application, allez dans le dossier racine de l'app et ouvrez le terminal à cet endroit. Pour faire le build, il suffit de run:

- docker-compose up --build