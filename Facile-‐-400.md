# 🟢 Facile (400 points)

## Lancer un conteneur simple (80 pts)
Objectif : Démarrer un conteneur à partir d’une image minimale et exécuter une commande.
Explication : Docker permet d’exécuter des applications dans des conteneurs isolés. Ici, nous utilisons une image ultra-légère, alpine, pour afficher un message.

***

## Exposer un service web (80 pts)
Objectif : Lancer un conteneur Nginx et le rendre accessible depuis l’hôte sur un port spécifique.
Explication : Les conteneurs fonctionnent en isolation, mais vous pouvez les rendre accessibles via des ports mappés. L’image nginx contient un serveur HTTP.
***
## Construire une image Docker personnalisée (80 pts)
Objectif : Créer une image contenant une page HTML statique et la tester.
Explication : Un Dockerfile permet de personnaliser une image. Vous allez copier une page HTML dans une image nginx et l’exécuter.

***

## Utiliser un volume persistant (80 pts)
Objectif : Stocker des fichiers persistants dans un volume pour ne pas perdre les données après l'arrêt du conteneur.
Explication : Par défaut, les données dans un conteneur sont perdues à sa suppression. Un volume Docker permet de stocker les fichiers même après l’arrêt.

***

## Utiliser une variable d’environnement (80 pts)
Objectif : Passer une variable d’environnement dans un conteneur et l’afficher.
Explication : Les applications conteneurisées peuvent recevoir des paramètres via des variables d’environnement, utilisées par le système.
