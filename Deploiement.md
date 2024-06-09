# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

Pour le déploiement de notre site web GatherGame nous avons choisi d'utiliser AWS pour plusieurs raisons.
Premièrement, en plus d'offrir une grande gamme de services avec des possibilités vraiment poussées pour les professionnels, il offre aussi des possibilités de déploiement simplifier ce qui est intéressant pour un premier site web et nous permettra d'améliorer nos réglages et les performances de notre site  de déploiement dans le futur sans devoir changer d'hébergeur. De fait qu'AWS soit vraiment complet il nous offre des fonctionnalités de sécurité. Aussi AWS est gratuit pendant un an, ce qui est intéressant pour nous, comme nous ne savons pas encore l'évolution du projet après ce cours, mais s'il doit persister dans le temps, AWS est parfait pour le faire évoluer dans le futur de manière professionnelle.

## 2. Technique de déploiement

<img width="1029" alt="deploy sh" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/58bf09e2-867c-4d55-8f9e-049946baccea">


Front-end : Notre front-end, développé avec React, est hébergé sur un VPS (AWS) configuré avec Nginx. Nginx est utilisé pour sa performance et sa fiabilité en tant que serveur web et reverse proxy.

Back-end : Le back-end, écrit en Node.js, est également déployé sur un VPS (AWS) distinct sous Nginx pour une gestion efficace des requêtes et une meilleure sécurité.

Base de données : Nous utilisons AWS RDS pour héberger notre base de données, ce qui offre des garanties en termes de sauvegarde, de récupération et de maintenance automatique.



## 4. Explication de la méthodologie de déploiement :

Notre processus de déploiement est géré manuellement, ce qui implique que chaque mise à jour ou modification du code doit être déployée manuellemen sur les serveurs appropriés par un des dévelopeur.

Déploiement du front-end : Le code source du front-end React est téléchargé manuellement via gitHub sur le serveur VPS sous Nginx où il est build sur le vps, puis déployé et lancé. Cette méthode permet un contrôle précis du moment de mise en ligne des modifications.
Déploiement du back-end : De manière similaire, le code du back-end Node.js est mis à jour manuellement. Le nouveau code est téléchargé via gitHub sur le serveur VPS correspondant, où il est déployé et redémarré pour refléter les changements.
Quant à la DB, elle est mise à jour sur RDS à chaque fois que des modifications importantes ont été effectuées dedans (modifications importantes dans les tables, ajouts ou suppressions de colonnes).
