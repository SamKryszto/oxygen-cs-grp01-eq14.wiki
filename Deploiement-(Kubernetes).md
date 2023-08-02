## Description

Pour déployer l'image de Oxygen sur Kubernetes, nous utilisons le pipeline de CircleCi. Les commandes de déploiement sont configurées dans .circleci/config.yml. Dans ce fichier, nous installons kubectl, nous créons un objet Secret Kubernetes en y insérant nos secrets CircleCi.

Nous utilisons aussi des fichiers de configuration dans la racine du projet pour faciliter le déploiement:

### deployment.yaml

Ce fichier dicte le port, les variables d'environnement (parfois tirées des secrets), les limites de ressource et la nomenclature associée au pod. 

### service.yaml 

Ce fichier crée un service de connexion interne (ClusterIP) afin de permettre aux autres pods d'accéder à Oxygen.

### .kube/kubeconfig

Ce fichier contient les informations d'accès au cluster de Kubernetes de notre équipe. 

## Outils

Nous utilisons Kubectl (https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/) en local pour valider nos déploiements.

Pour faire des vérifications sur nos déploiements, nous utilisons les commandes suivantes en bash:

### export KUBECONFIG="pathToKubeConfig"

Permet de s'authentifier auprès du cluster Kubernetes (ex. export KUBECONFIG="/c/Users/BLACK/GitHub/Metrics-grp01-eq14/.kube/kubeconfig")

### kubectl get pods

Permet de récupérer les pods de déploiement (par id) et de voir leur statut.

###  kubectl logs nomDuDeploiement  -n grp1-team14-namespace

Permet d'accéder aux logs d'un pod en particulier (ex. kubectl logs cronjob-deployment-76fc688497-nwvhq  -n grp1-team14-namespace)

### kubectl delete deployments --all -n grp1-team14-namespace      

Permet de supprimer tous les déploiements

## Notes

Notre fichier de configuration CircleCI efface les secrets précédents à chaque déploiement. Si ces secrets sont effacés manuellement, une erreur surviendra lors du déploiement. Il faut donc créer l'objet secret manuellement ou bien effacer la ligne du fichier de configuration qui supprime les secrets au préalable.
