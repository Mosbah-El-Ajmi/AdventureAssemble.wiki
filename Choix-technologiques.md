# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**NodeJS**

## 1.1 Justification du choix 

1. **Évolutivité et performances** : Node.js utilise un modèle de programmation asynchrone non bloquant, ce qui lui permet de gérer de nombreuses connexions simultanées avec une efficacité accrue. Cela le rend particulièrement adapté aux applications en temps réel telles que les jeux en ligne, où la latence et la réactivité sont essentielles.

2. **Large écosystème et modules NPM** : Node.js dispose d'un vaste écosystème de modules npm (Node Package Manager) qui offre une multitude de packages prêts à l'emploi pour différentes fonctionnalités. Cela facilite le développement en permettant de tirer parti de solutions existantes pour des tâches courantes telles que la gestion des bases de données, la gestion des sessions utilisateur, etc.

3. **JavaScript côté serveur et côté client** : Node.js permet d'utiliser JavaScript aussi bien côté serveur que côté client, ce qui peut simplifier le développement en utilisant un langage de programmation cohérent sur l'ensemble de la pile technologique. Cela peut également faciliter la réutilisation du code entre le backend et le frontend.

4. **Facilité de mise à l'échelle** : Node.js facilite la mise à l'échelle horizontale grâce à sa capacité à gérer de nombreuses connexions en parallèle. De plus, des plateformes de déploiement telles que AWS, Azure et Google Cloud offrent un support natif pour Node.js, ce qui facilite la mise en place d'une infrastructure scalable.

5. **Communauté active et support** : Node.js bénéficie d'une communauté active de développeurs et de contributeurs, ce qui signifie qu'il est facile de trouver de l'aide, des tutoriels et des ressources en ligne pour résoudre les problèmes et améliorer le développement.


# 2. Backend : base de données

Pour notre base de données, nous avons pris une db relationnel en sql avec MySQL.

## 2.1 Justification du choix 
Pour notre base de données nous avons opté pour une base de données relationnelle avec MySQL. Nous avons choisi MySQL pour sa structure relationnelle pour pouvoir gérer les liens entre les missions les utilisateurs et les parties. Ce qui nous permet de réaliser des requêtes plus complexe qui impliquent plusieurs tables de la db et MySQL est parfait pour ça. Aussi , il y a une grande communauté derrière ce qui est pratique en cas de problème pour la documentation. Et pour finir MySQL est gratuit et est donc très intéressant pour notre projet. MySQL est donc complet et fiable, donc parfait pour notre site web.

# 3. Frontend

**React**

## 3.1 Justification du choix 

1. **Composants réutilisables et modulaires** : React encourage le développement d'interfaces utilisateur modulaires grâce à son approche basée sur les composants. Cela permet de créer des éléments d'interface réutilisables et de les composer pour former des interfaces utilisateur complexes, ce qui est particulièrement utile dans le cas d'une application de jeux en ligne avec divers éléments d'interface.

2. **Virtual DOM et performances** : React utilise un Virtual DOM pour optimiser les mises à jour du DOM, ce qui améliore les performances en réduisant le nombre de manipulations directes du DOM. Cela est important pour les applications de jeux en ligne où la réactivité de l'interface utilisateur est cruciale.

3. **Unidirectionnalité des données (flux de données unidirectionnel)** : React encourage l'utilisation d'un flux de données unidirectionnel, ce qui simplifie la gestion de l'état de l'application et réduit les risques de bugs liés à des états inattendus. Cela est particulièrement bénéfique dans le contexte d'une application de jeux en ligne où la gestion de l'état et des interactions utilisateur est complexe.

4. **Écosystème dynamique et support de la communauté** : React bénéficie d'un écosystème dynamique avec de nombreuses bibliothèques et outils complémentaires qui facilitent le développement d'applications frontend. De plus, la communauté React est vaste et active, offrant un soutien important sous forme de documentation, de tutoriels et de contributions open source.

5. **Compatibilité avec d'autres technologies frontend** : React peut être combiné avec d'autres technologies frontend telles que Redux pour la gestion de l'état, React Router pour la navigation, et diverses bibliothèques de composants UI. Cela offre une grande flexibilité dans la conception et le développement de l'interface utilisateur de l'application de jeux en ligne.

