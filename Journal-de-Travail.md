## 08.01.2017

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 08:00-15:00 | Ajout d'un champ spécial pour la position d'une étape. Le champ contient une map sur laquelle il est possible de déplacer un marker pour choisir la position. Il est possible également de rentrer une adresse et une latitude ou longitude directe. Création d'une "overview" map affichant un marker pour chaque étape d'un parcours liés par une ligne (ligne peu utile). Changement du système de création des étapes, on ajoute une seule étape par page et on peut choisir de "Sauver et ajouter une autre". C'est moins brouillon que de tout avoir sur la même page. Je garderai cependant la page avec les formulaires dynamiques pour laisser le choix à l'utilisateur. | Les fonctionnalités de base de l'administration sont toutes implémentées et est utilisable e façon correcte. **Reste maintenant à solidifer le tout avec de la validation et à rendre plus agréable l'utilisation grâce à l'UI** |

## 07.01.2017

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 08:00-17:00 | Réarrangement du formulaire d'ajout d'un parcours. Ajout d'un formulaire inline (ajout multiple sur la même page) pour les parcours. Création d'un dashboard d'administration avec derniers parcours, stats et boutons d'actions. Création de la page d'overview d'un parcours (nom, description et ses étapes). Ajout d'un datetime picker pour les dates de validité d'un parcours. Mise à jour de la template de base, on peut maintenant avoir du js et css spécifique sur chaque template grâce à des blocs "styles" et "js". Ajout de la liste des étapes. Création des qrcodes pour chaque nouvelle étape. | Le formulaire multiple sur une seule page s'avérera plus tard ne pas être pratique. |

## 01.12.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 09:30-11:30 | Discussion de l'avancée avec M. Grunenwald. L'idée d'une application fonctionnelle hors-ligne (ré)apparait (commentaire déjà survenu lors d'un échange avec M. Blanc). Il faudrait donc récupérer en local toutes les informations relatives à un parcours lors du scan d'un code afin de ne pas avoir besoin du réseau par la suite. **Mise à jour** : journal de travail, documentation et planification. | L'application client n'étant pas le point central du projet, je garde cela en tête et l'implémenterai éventuellement plus tard. |

## 23.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 16:00-18:00 | Ajout de la fonctionnalité d'authentification avec tokens de django-rest-framework. La méthode du token semble être adaptée à une utilisation client-serveur basique. _[Token authentication is appropriate for client-server setups, such as native desktop and mobile clients.](http://www.django-rest-framework.org/api-guide/authentication/)_ | Un endpoint de l'API nécessitant l'username et le password (/api/v1/api-token-auth) renverra le token qui devra être intégré à l'entête de toutes les prochaines requêtes pour passer les contrôles. |

## 22.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 13:00-15:00 | Petit setup réseau local avec VM pour test des appels sur l'API en conditions "réelles". Documentation sur les possibilités pour appels à API sur Android. [Spring](http://projects.spring.io/spring-android/) et [Retrofit](https://square.github.io/retrofit/) semblent être intéressants. Je me penche vers Retrofit pour sa facilité de mise en place. Après implémentation, les appels de base vers leur API de démo fonctionne, reste à faire la même chose sur l'API snapventure.   | |

## 18.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 19:00-21:00 | Lancement d'Androïd Studio pour comparer la faisabilité rapide d'une mini-app pour tester l'API. Sans efforts, je fais fonctionner un scan de barcode + qrcode efficace. Je vais donc privilégier une application native dans un premier temps avant d'éventuellement repasser sur une webapp.  | **Scanner de qrcode sur Android** : par défaut, zxing nécessite l'installation de leur app de scan pour permettre de scanner dans sa propre application https://github.com/zxing/zxing 👎 Après quelques recherches, je trouve une version _embedded_ de la chose qui conviendra parfaitement : https://github.com/journeyapps/zxing-android-embedded |

## 17.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 8:15-11:30 | Création d'une **fixture** pour permettre le remplissage pour tests de la base de données. Contient 4 utilisateurs, 1 parcours de 5 étapes et des scans variés. Mise en place angular+ionic pour création d'une petite application de test cross platform ready. **Mise en place pour push initial** :  fichier .env avec clés, noms, accès et debug mode. génération de requirements.txt pour l'installation des dépendances. **Édition des documents sur le git**, rédaction du rapport. | **Fixture** : https://docs.djangoproject.com/en/1.10/howto/initial-data/ la différence entre fixtures & seeds : fixtures prévues pour les données de test et seeds pour les données vitales au fonctionnement de l'app (initialiement). [ici](http://stackoverflow.com/questions/29138077/rails-fixtures-vs-seeds) et [là](http://stackoverflow.com/questions/25818899/what-is-the-difference-between-rake-dbseed-and-rake-dbfixturesload) **WebApp** : Je commence déjà à perdre beaucoup de temps dans l'installation / configuration 👎 . J'hésite à me pencher plutôt vers une petite application native pour effectuer mes tests. **Ionic Barcode** https://www.thepolyglotdeveloper.com/2016/02/add-barcode-scanning-functionality-to-your-ionic-2-app/ et https://ionicframework.com/docs/v2/native/barcode-scanner/ |


## 10.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 8:15-11:30 | Disucssion avec M. Grunenwald, la question de la récupération du dernier code à scanner dans un parcours se pose. Je pense ajouter un état aux scans qui permettront de savoir si l'une des étapes parentes a été scannée et est ok. | Les tests unitaires django peuvent être une bonne chose (recommandé). Les éléments fixes de base comme les états de scan devront être ajoutés dans le fichier de seed. Pour faire les queries de test (création + récupération) https://docs.djangoproject.com/en/1.10/topics/db/queries/ |

En résumé lors du scan d'une étape : 
* Si l'utilisateur n'est pas authentifié -> Demande d'authentifiaction, sinon
* Si le parcours n'est pas commencé -> Envoyer sur la page de démarrage du parcours, sinon
* Si le parcours est commencé, mais que l'une ou plusieurs des étapes a/ont été sautée/s : message et renvoyer sur la première étape manquante, sinon
* Si toutes les étapes précédentes ont été scannées en état ok : afficher le contenu de l'étape et envoyer sur la suivante.  

Les codes d'état des scans définis sont les suivants : 
* 600 | Unauthenticated User
* 700 | Unstarted Journey
* 800 | Step Successfully Scanned
* 900 | Missing Previous Step Scan

On détermine si le contenu d'une étape peut être affiché **si toutes les étapes parentes ont été scannées avec l'état ok.** (Cela ne fonctionne que pour les parcours en ligne droite). Pour convenir à un modèle en graphe, il faudrait déterminer tous les chemins possible et tester pour chacun si tous les noeuds ont été scannés : 
https://www.python.org/doc/essays/graphs/ (voir fonction find all paths).

## 9.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 21:00-22:00 | Insertion de données fictives à la main dans la base de données pour test manuel d'un parcours et des différents cas de figures lors de la réalisation d'un parcours (scan et parcours non commencé, scan et steps précédentes pas toutes scannées, scan correct, ...) | |

## 8.11.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 19:00-20:00 | Retouche des modèles pour être "graph ready" -> création d'une table Edges contenant les relations entre les noeuds (steps) en tant que paires parent/enfant. | |

## 2.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 19:00-20:00 |Création des modèles de l'application. Premières migrations. Création d'un parcours de base via l'admin par défaut de Django. Correction et migration pour les quelques champs qui peuvent rester vides. Comment gagner des heures de travail facilement sur la création des modèles ? -> http://mmcardle.github.io/django_builder/#/models| Il faut maintenant tester les différents cas de figure d'un parcours avec les données entrées "à la main". **Réflexion** : pour le qrcode, enregistrer l'image comme fichier, en base64 ou BLOB dans DB ou générer quand nécessaire ? **Décision** : générer le qrcode quand nécessaire. Car : Pas top d'enregistrer toutes les images de qrcodes générés pour toutes les steps, mauvaise pratique de sauver en BLOB ou Base64 dans la DB, surtout si cela peut-être évité. |
| 20:00-21:00 | Mise en place API avec les modèles précédemment créés (serializers, api, djangorestframework). Test basique de la récupération des ressources. | La phase "sandbox" est bientôt terminée, les fichiers seront bientôt pushés sur la forge, la toute base du projet étant correctement mise en place (reste encore à faire des tests pour laisser passer le moins d'oublis possible). |
* django-admin startapp snapventure
* création des modèles dans snapventure/models.py
* configuration de l'admin dans snapventure/admin.py
* django manage.py makemigrations
* django manage.py migrate
* python manage.py runserver
* --> localhost:8000/snapventure/api/v1/[journey / step / type / scan]

## 1.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 18:00-19:00 | Setup de l'environnement définitif de travail avec mysql.| Les choses sérieuses peuvent commencer. Les différents choix pour le couple django/mysql. J'ai opté pour la solution recommandée par la doc django. |


* virtualenv env
* source env/bin/activate
* pip install django
* pip install mysqlclient
* pip install djangorestframework
* pip install Pillow
* -> https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
* -> http://www.django-rest-framework.org/tutorial/quickstart/



## 31.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 17:00-19:00 | Utilisation de l'app django : **djangorestframework** pour la mise en place de l'interface REST. Fonctionne du premier coup, comme sur des roulettes. Tentative de liaison entre django et la DB Mongo. **C'est à ce jour incompatible.** Il existe des apps django qui font le lien mais elles sont basées sur _django-nonrel_ qui ne supporte pas les dernières release de Django (-> 1.5 vs 1.10). Premier faux-pas. J'avais vu qu'il existait une possibilité de lien entre NoSQL et Django mais je n'avais pas contrôlé les versions. Je ferai des double-check à partir de maintenant. Je vais donc (à contrecoeur) laisser tomber mongoDB et revenir sur un schéma classique SQL (MySQL) **officiellement** supporté par Django.  | http://stackoverflow.com/questions/32256173/django-1-8-and-mongodb & https://github.com/django-nonrel |

## 23.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 19:00-21:00 | Mise en place d'un environnement virtuel, installation de django et prise en main. Pas encore de lien avec la DB Mongo ni de REST qui viendront par la suite. | https://docs.djangoproject.com/en/1.10/intro/tutorial01/ |

## 13.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 17:00-19:00 | Croquis papier des interfaces d'administration (création de parcours). | - |

## 12.10.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 18:00-20:00 | Conception schéma base de données. Utilisation et essais asvec MongoDB en ligne de commandes. | http://blog.mongodb.org/post/87200945828/6-rules-of-thumb-for-mongodb-schema-design-part-1 |

## 29.09.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 09:15-10:30 | Entretien avec M. Grunenwald et discussion sur la suite des événements | - |
| 10:45-12:00 | Mise en place du git, ajout du JT et des liens & références dans le wiki, documentation Django/REST/MongoDB. Création d'un squelette de rapport (rapport à trous) | - |

Objectif suivant : Documentation technologique / Conception interfaces graphiques / Conception DB

## 28.09.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 13:00-15:30 | Création du document de choix des technologies, Use Case détaillé et schéma de fonctionnement | - |

## 22.09.2016

| Heures        | Tâche          | Commentaire  |
| ------------- |-------------| -----|
| 08:00-10:30 | Accueil sur le site de Saint-Imier, premier entretient avec M. Grunenwald pour présentation des objectifs | - |
| 10:30-12:00 | Création du projet sur Github, création d'un JT sur Excel | Idée Excel abandonnée pour git |

Objectif suivant : Choix des technologies et planification Gantt

