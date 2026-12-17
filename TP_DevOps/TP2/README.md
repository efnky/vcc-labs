# Etape 1

- Pourquoi est-il nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry ?

**Le serveur Jenkins à pour but de récupérer le code depuis un répertoire github et d'exécuter les opération de la pipeline défini dans le Jenkinsfile. Pour cela Jenkins à donc besoin de communiquer avec VM-Registry afin d'y mettre les images docker des micro-service utiliser par la machine VM-K8s. Et communiquer avec la machine VM-K8s afin de pouvoir dire à kubernetes d'exécuter les opération spécifier dans les manifest présent sur le répertoire github (de déployer les service).**

- Quel est le rôle de Jenkins dans la chaîne CI/CD ?

**Le role de Jenkins dans la chaîne CI/CD est de récupérer le code du projet présent sur le répertoire github, de générer les images docker des service, de mettre ces image dans la Registry et d'informer kubernetes des actions à effectuer en lui donnant les manifests Deployment et Service.**

# Etape 2

- Quelles opérations réalisées manuellement dans le TP1 ont été automatisées par Jenkins ?

**Les opération réaliser durant le TP1 qui ont été automatiser par Jenkins sont la récupération du code sur github, la création des images docker, la publication des images sur la registry et les commande kubernetes pour réaliser les action spécifier dans les manifests Deployment et Service**.

- Votre pipeline comporte plusieurs étapes. Que se passe-t-il si la construction de l’image calculator-sub échoue ?

**Si cette étape echoue, toute la pipeline s'arrête par défaut et aucune des étapes suivante n'est effectué, elles sont toute ignoré. Seul le post est toujours exécuté en cas de prise en charge de failure et always**

- Le Webhook GitHub est la méthode la plus utilisée en entreprise dans une chaîne CI. Quelles opérations devriez-vous faire pour la mettre en place dans votre architecture ?

**Les opération à effectuer serait aller dans les paramètre de github, dans la section Webhook, ajouter un nouveau Webhook, dans la section URL, préciser l'URL de notre serveur Jenkins et préciser le format d'envoie des informations (Json par exemple), saisir les évènement qui permette de déclencher le Webhook et en option on a la possibilité de saisir un Secret qui est une clé secrète afin par exemple de limité les requète entrante dans Jenkins à uniquement celle provenant de github.**

# Etape 3

- Pourquoi Jenkins doit-il disposer d’un accès à l’API Kubernetes ?

**Jenkins possède une partie CI et une partie CD. Or dans sa partie CD, celui-ci exécute des commande kubernetes afin d'appliquer, d'éxécuter les information contenu dans les manifest Deployement et Service pour créer les Pods et exécuté les images des services.**

- Quelles étapes du job Jenkins correspondent à la CI, et lesquelles correspondent à la CD ?

**Les étape du job Jenkins qui corresponde à la CI sont, la récupération du code sur le répertoire github, la création des images docker et l'envoie/publication des images docker sur la Registry. Les étape qui corresponde à la CD sont, le déploiement sur kubernetes (informer kubesnetes des action à réaliser en lui donnant les manifests **Deployment** et **Service**).**

- Quel est le parcours d’une modification du code source depuis le "git push" jusqu’à l’application Calculator ? Pour chaque étape, indiquez l’outil ou la technologie qui intervient.

**Les différenté étapes sont:** 
1) Récupération du code:
   1) Il y a une analyse du répertoire et des différent commit qui est réaliser toutes les 5 minute par le serveur Jenkins.
   2) Une fois un nouveau commit détecter, le serveur jenkins va utiliser git pour récupérer le se dernier commit via des git fetch
2) Compilation du code (création des images dockers):
   1) Jenkins va utiliser docker et les Dockerfile pour lancé la compilation des différente images docker des microservice du code.
3) Publication du code sur la registry:
   1) Jenkins va utiliser docker avec docker push afin de publier les image docker construite et enregistrer en local dans la registry de notre cluster
4) Vérification de l'accès et de la connection à l'API de kubernetes
   1) Jenkins va utiliser kubernetes afin de récupérer les addresse du cluster et de vérifier les autorisation pour exacuté des commande kubernetes. (ex: kubectl config current-context)
5) Dépoloiement des pods kubernetes
   1) Jenkins va utiliser l'API kubernetes afin d'appliquer ou de réappliquer les manifeste de déploiement des pods de l'application microservice (ici les **deployment** et les **service**) avec "kubectl apply -f"
   2) Kubernetes va alors avec les nouveau manifest deployment et service avoir un nouvelle état désiré et déployer/redéployer les pods correspondant grâce au images de la registry pour revenir à cette état désirer avec la bonne version des images.