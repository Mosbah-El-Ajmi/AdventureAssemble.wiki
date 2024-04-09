# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

L'API renvoie toujours les résultats en format JSON.

Si une erreur survient les méthodes renvoie un code d'erreur 500.

## 2. Documentation de l'API


 API | Parametre | Description | Réponse | Erreur 
 ----- | ------------- | ---------- | -------------- |------
 Get /joueurs | aucun | Récupère la liste de l'ensemble des joueurs dans la DB | Json: [ {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points}, {...} ] |  ...    |
Get /joueurs/id/:id | id: id du joueur | Récupère un joueur avec son id dans la DB | Json: {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points} |  ...    |
Get /joueurs/utilisateur/:id | id: id de l'utilisateur | Récupère la liste de l'ensemble des joueurs d'un même utilisateurs dans la DB | Json: [ {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points}, {...} ] |  ...    |
Get /joueurs/partie/:id | id: id de la partie | Récupère la liste de l'ensemble des joueurs d'une même partie dans la DB | Json: [ {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points}, {...} ] |  ...    |
----- | ------------- | ---------- | -------------- |------
Get /missions| aucun | Récupère la liste de l'ensemble des missions dans la DB | Json: [ {id_mission, nom_mission, description_mission, public, auteur_id, destinataire_id, partie_id, points}, {...} ] |  ...    |
Post /missions| nom_mission, description_mission, public, auteur_id, destinataire_id, partie_id, points | Ajoute une missions a la table des 'Missions' dans la DB | Ajoute une mission avec ces paramètres à déterminer: {nom_mission, description_mission, public, auteur_id, destinataire_id, partie_id, points} |  ...    |
----- | ------------- | ---------- | -------------- |------
Get /missions_active| aucun | Récupère la liste de l'ensemble des missions active dans la DB | Json: [ {id_mission_active, id_joueur, id_mission, date_debut, date_fin, id_status}, {...} ] |  ...    |
Get /missions_active/joueur/:id| id: id du joueur | Récupère la liste de l'ensemble des missions active d'un joueur dans la DB | Json: [ {id_mission_active, id_joueur, id_mission, date_debut, date_fin, id_status}, {...} ] |  ...    |
Get /missions_active/status/:id| id: id du status | Récupère la liste de l'ensemble des missions active avec un certain status (ex: active, en cours,...) dans la DB | Json: [ {id_mission_active, id_joueur, id_mission, date_debut, date_fin, id_status}, {...} ] |  ...    |





* getAllJoueurs : renvoie un tableau avec des informations sur les joueurs : Pour chaque joueur, {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points}.

* getJoueursById : 1 paramètre : 'id'. Renvoie le joueur qui a l'ID donnée, formaté comme pour getAllJoueurs.

* getJoueursByIdUtilisateur : 1 paramètre : 'id'. Même chose que getJoueursById mais sélectionne le joueur dont l'id utilisateur vaut 'id'.

* getJoueursByIdPartie : 1 paramètre: 'id'. Même chose mais on sélectionne les joueurs qui sont dans une partie qui vaut 'id'.

* getAllMissions : renvoie un tableau avec des informations sur les missions : pour chaque missions, {id_mission, nom_mission, description_mission}.

* getAllMissionsActives : renvoie un tableau avec des informations sur les missions actives dans la partie : pour chaque mission active, {id_mission_active, id_joueur, id_mission, date_debut, date_fin, id_status}.

* getMissionsActivesByJoueur : 1 paramètre : 'id'. Même chose mais on ne revoie que les mission du joueur qui a cette id (id_joueur).

* getMissionsActivesByStatus : 1 paramètre : 'id'. Cette fois ci on sélectionne les missions actives qui ont le statut indiqué dan le paramètre 'id'.

## 3. Outils utilisés pour développer et tester l'API 

Pour tester nos API nous avons utilisé l'outil Postman car, l'offre de nombreux avantages, notamment la possibilité de collaborer efficacement sur un projet API. La fonctionnalité de collaboration permet à plusieurs développeurs de travailler ensemble sur une même API, ce qui favorise une création, une itération et un test plus rapides et plus efficaces. De plus Postman est gratuit et avec ses fonctionnalités avancées et sa facilité d'utilisation, il offre une solution bénéfique pour nos besoins sans nécessiter de frais supplémentaires.

### Voici quelques exemples de tests

Test 'get' pour les missiosns:
<img width="1281" alt="get" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/08881dab-7627-4292-a697-d3f0d3e8c8a3">

Test 'post' pour les missiosns:
<img width="1282" alt="post" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/71f96cb8-41c2-46a1-8f05-1b098125bd4b">

