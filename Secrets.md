## Description

Afin de protéger nos variables d'ennvironnement sensibles, nous utilisons des secrets CircleCI. Ces secrets sont:

- TOKEN : TOKEN de l'API HVAC
- HOST : Hôte de l'API HVAC
- T_MAX : température maximum
- T_MIN : température minimum
- TICKETS : tickets d'utilisation de l'API HVAC
- DATABASE : données de connexion à la DB

Les secrets CircleCI sont insérés dans l'environnement lors du déploiement automatique de l'application. Leur présence est testée par nos tests unitaires pendant la phase de déploiement.

## Note

Nous avons choisi CircleCI en raison de sa simplicité d'utilisation. Cependant, CircleCI ne supporte pas l'utilisation des secrets GitHub, car il possède ses propres secrets qui sont utilisés exactement de la même façon.