# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

***Le schéma de la db est un croquis, il peut encore changer.***

<img width="582" alt="schema db" src="https://github.com/Mosbah-El-Ajmi/AdventureAssemble/assets/92804246/db22bacf-56dc-48ab-aa33-d580d67a4da7">

Pour notre base de données, nous voudrions partir sur une base de données relationnelle.
Dans cette base de donnée, il y aurait les utilisateurs qui pourraient être dans une ou plusieurs parties. Dans ces parties, il y aurait les joueurs avec la liste de leur mission à faire et à faire ainsi que leurs points totaux. Donc, chaque joueur de la partie serait relié à leur liste de missions, qui elle se compose des missions de base, des missions ajoutées par les joueurs et des missions d'évènement. Pour les missions personnalisées, on aurait le joueur à qui elle est destinée et aussi le joueur qui l'a créée. Pour toutes les missions, on aurait le mode de validation (photos ou autre) et les points qu'elle donne une fois validée.

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

Pages :
- Accueil
- Création de compte
- Connexion

Une fois connecté:

- Liste des parties en cours
- Formulaire pour créer une partie

Dans une partie:

- Missions
- Page pour proposer des missions
- Tableau des scores
- Historique des missions

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]


## 3.2 Apparence

Page d’accueil :
![Adventure Assemble – Chromium](https://github.com/Mosbah-El-Ajmi/AdventureAssemble/assets/147056896/f5f9ea6d-32a8-4ede-b484-ced3cca1c63a)