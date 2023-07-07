## Description

Afin de s'assurer de la qualité du code et de l'acceptation des tests, nous des pre-commit Git hooks.

Les hooks font : 
- l'exécution des tests unitaires sur Docker desktop dans une image déployée automatiquement. Le container est effacé par la suite.
- Linting avec pylint au niveau local (code source).
- Formatage avec black au niveau local (code source).

## Pré-installation et exécution

Puisque pre-commit, black et pylint s'exécutent localement, il faut les installer avec pip. Assurez-vous aussi d'avoir installé python localement au préalable. Dans le terminal du projet, faites:

- pip install pylint black pre-commit
- pre-commit install (une fois que cette commande est faite, les commit devraient faire exécuter les hooks)
- pre-commit run --all-files (exécute les hooks)

## Notes

Le linting utilise un fichier .pylintrc qui définie les fautes à ignorer.

