## Description

les tests unitaires permettent de vérifier que les variables d'environnement ont bien été déclarées en utilisant les secrets de CircleCI, Ces variables sont:
- TOKEN
- HOST
- T_MAX
- T_MIN
- TICKETS
- DATABASE

## Étapes pour exécuter les tests

Il faut d'abord avoir configuré l'environnement ([voir Création de l'application](https://github.com/SamKryszto/Metrics-grp01-eq14/wiki/Cr%C3%A9ation-de-l'application))

Dans le terminal du repositoire: 
- pipenv run pytest
