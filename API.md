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

* getAllJoueurs : renvoie un tableau avec des informations sur les joueurs : Pour chaque joueur, {id_joueur, id_utilisateur, id_partie, pseudo, nombre_points}.

* getJoueursById : 1 paramètre : 'id'. Renvoie le joueur qui a l'ID donnée, formaté comme pour getAllJoueurs.

* getJoueursByIdUtilisateur : 1 paramètre : 'id'. Même chose que getJoueursById mais sélectionne le joueur dont l'id utilisateur vaut 'id'.

* getJoueursByIdPartie : 1 paramètre: 'id'. Même chose mais on sélectionne les joueurs qui sont dans une partie qui vaut 'id'.

* getAllMissions : renvoie un tableau avec des informations sur les missions : pour chaque missions, {id_mission, nom_mission, description_mission}.

* getAllMissionsActives : renvoie un tableau avec des informations sur les missions actives dans la partie : pour chaque mission active, {id_mission_active, id_joueur, id_mission, date_debut, date_fin, id_status}.

* getMissionsActivesByJoueur : 1 paramètre : 'id'. Même chose mais on ne revoie que les mission du joueur qui a cette id (id_joueur).

* getMissionsActivesByStatus : 1 paramètre : 'id'. Cette fois ci on sélectionne les missions actives qui ont le statut indiqué dan le paramètre 'id'.

## 3. Outils utilisés pour développer et tester l'API 