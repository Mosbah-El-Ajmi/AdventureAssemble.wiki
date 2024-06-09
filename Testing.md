# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Idem]


## 2.3 Tests end-to-end : Bilan 

[Idem] 

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Mosbah El-Ajmi

### Bilan Personnel de la Réalisation des Tests

Pour la réalisation des tests du composant `CreerMissionPage`, j'ai procédé à plusieurs vérifications afin de m'assurer que toutes les fonctionnalités essentielles de ce composant sont correctement implémentées et fonctionnelles. Voici un bilan personnel détaillé :

1. **Objectifs des Tests** :
   - Vérifier le rendu correct du composant.
   - S'assurer que l'interface utilisateur réagit correctement aux interactions de l'utilisateur.
   - Valider le bon fonctionnement de la création de mission, incluant les notifications de succès et de gestion des erreurs.

2. **Ce que j'ai testé** :
   - **Rendu Initial** : J'ai vérifié que tous les éléments de l'interface (titres, champs de saisie, boutons) s'affichent correctement lors du premier rendu du composant.
   - **Interaction Utilisateur** : J'ai testé l'ouverture et la fermeture du modal de création de mission, ainsi que la soumission du formulaire.
   - **Soumission de Formulaire** : J'ai simulé la soumission du formulaire avec des valeurs correctes pour vérifier l'affichage de la notification de succès.
   - **Gestion des Erreurs** : J'ai testé la gestion des erreurs en simulant une défaillance du réseau ou du serveur lors de la soumission de la mission.

3. **Lien vers le Code de Test** :
   - Le code de test est inclus ci-dessus et peut être trouvé dans le fichier `CreerMissionPage.test.js` de notre projet.

4. **Nombre de Tests Réalisés et Philosophie des Tests** :
   - **Tests Réalisés** : Trois tests principaux ont été réalisés.
     - Rendu correct du composant.
     - Affichage de la notification de succès après la création de la mission.
     - Gestion des erreurs lors de la création de la mission.
   - **Tableaux de Valeurs Input/Output** :
     - Pour le premier test, aucune valeur d'entrée spécifique n'est nécessaire puisque nous vérifions simplement le rendu initial.
     - Pour le deuxième test, les valeurs suivantes ont été utilisées :
       | Champ             | Valeur                |
       |-------------------|-----------------------|
       | Nom de la mission | "Test Mission"        |
       | Instructions      | "Test Instructions"   |
       | Points            | "200"                 |
       | Difficulté        | "2"                   |
     - Pour le troisième test, les mêmes valeurs que pour le deuxième test ont été utilisées, mais avec une simulation de rejet de la requête fetch pour tester la gestion des erreurs.

[Lien vers le fichier CreerMissionPage.test.js](https://github.com/Mosbah-El-Ajmi/GatherGame/blob/main/frontend/src/test/CreerMissionPage.test.js)

### Conclusion

Les tests réalisés pour le composant `CreerMissionPage` couvrent les aspects fondamentaux de son fonctionnement, en s'assurant que :
- Le rendu initial du composant est correct.
- L'utilisateur peut interagir avec l'interface et soumettre une mission avec succès.
- Les erreurs potentielles sont correctement gérées et signalées à l'utilisateur.


## 4.2 SINGH Harmanpreet

## Bilan Personnel de la Réalisation des Tests pour les Composants Graphiques    

### 1. Objectifs des Tests :    
 Assurer l'intégrité visuelle des composants graphiques.    
 Garantir la réactivité et l'interactivité des composants en réponse aux actions de l'utilisateur.    
 Valider la fiabilité de la récupération des données à partir de l'API.     
***

### 2. Ce que j'ai testé :



Rendu Initial : J'ai vérifié que les composants Graphiques et Carte sont correctement rendus et présentent les éléments visuels attendus, comme les titres, les valeurs et les icônes, en accord avec les données fournies.     
Interaction Utilisateur : J'ai testé les interactions de l'utilisateur avec les cartes graphiques en simulant des clics pour étendre et réduire les cartes, m'assurant ainsi que les changements d'état se produisent de manière fluide et conforme aux attentes.      
Récupération de Données : J'ai validé la récupération et l'affichage des données à partir du contexte et de l'API, en m'assurant que les informations sont correctement actualisées et que les erreurs sont gérées de manière adéquate, garantissant ainsi une expérience utilisateur sans heurts.      
***

### 3. Lien vers le Code de Test :

Vous pouvez consulter les tests inclus dans les fichiers Graphiques.test.js, carte.test.js et graData.test.js de notre projet.     
[Carte.test.js](https://github.com/Mosbah-El-Ajmi/GatherGame/blob/main/frontend/src/test/Carte.test.js)          
[Graphiques.test.js](https://github.com/Mosbah-El-Ajmi/GatherGame/blob/main/frontend/src/test/Graphiques.test.js)    
[graData.test.js](https://github.com/Mosbah-El-Ajmi/GatherGame/blob/main/frontend/src/test/graData.test.js)     

***

### 4. Nombre de Tests Réalisés et Philosophie des Tests :       

Trois tests principaux ont été réalisés, chacun visant à valider un aspect clé du fonctionnement des composants graphiques :    

Rendu correct des composants Graphiques et Carte.    
Réactivité et interactivité des cartes graphiques en réponse aux actions de l'utilisateur.    
Fiabilité de la récupération des données à partir du contexte et de l'API, avec une gestion appropriée des erreurs.   

***

### 5. Tableaux de Valeurs Input/Output :

Pour les tests de rendu initial, aucune valeur d'entrée spécifique n'est nécessaire.    
Pour les tests d'interaction utilisateur, j'ai utilisé des simulations de clics pour étendre et réduire les cartes.    
Pour les tests de récupération de données, j'ai simulé les réponses de l'API à l'aide de axios-mock-adapter, couvrant les scénarios de succès et d'échec.    


***
### Conclusion

Ce bilan personnel reflète ma méthodologie de test axée sur la garantie de la qualité et de la performance des composants graphiques de notre application, assurant ainsi une expérience utilisateur optimale.

## 4.3 Abraham Louis

### Tests unitaires sur la page de classement

[Lien vers le fichier Table.test.js](https://github.com/Mosbah-El-Ajmi/GatherGame/blob/main/frontend/src/test/Table.test.js)

Ce qui est testé :
* Le rendu initial
* Le fait que les colonnes numériques soient bien des nombres
* Le tri par chaque colonne quand on clique sur le nom de la colonne.

## 4.4 Verkyndt Jérôme

### 1. Objectifs des Tests :  

Comme le but de ma user story est d'afficher au joueur ses missions et pouvoir les valider ou les abandonner, j'ai testé les différentes API utilisées dans le front de la page pour voir si elles apportaient les bonnes données sur le front et faisaient les bonnes actions dans la DB.

### 2. Ce que j'ai testé :

J'ai testé mon API qui récupère les missions d'un joueur grâce à son id. Pour le test avec postman, j'ai fait avec "2" comme id du joueur et on peut voir que le back nous renvoie bien les informations des missions du joueur "2".

<img width="1040" alt="recup 1" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/c832757a-bdab-4d98-9ca7-f1487e1306b3">
<img width="1044" alt="recup 2" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/b7cd0a85-2d32-4c74-a7c1-76528d8cb8e6">

J'ai testé aussi les API liés aux boutons validés et abandonnés qui changent le statu de la mission dans la DB. Et elle retourne toute un code 200 donc elle fonctionne correctement.

bouton valider:

<img width="1041" alt="valider" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/75efd8d8-dc2b-49e9-aae7-bbf4e85d33d4">

bouton abandonné:

<img width="1043" alt="abandonner" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/19fb321a-8018-42c3-8ff0-b81b9994a1f2">
