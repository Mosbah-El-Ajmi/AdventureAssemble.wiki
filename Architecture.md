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

<img width="585" alt="back" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/6675bead-1d77-471e-a23a-c89142d968be">

Pour notre back, le code est organisé dans plusieurs dossiers. 
* Le dossier contrôlé contient les différentes requêtes SQL des API. 
* Le dossier route contient les routes de chaque requête SQL qu'il y a dans les dossiers contrôlés.

## 1.2 Diagramme de classes UML

<img width="791" alt="uml dev3" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/2606883a-c0f3-46ba-ac6b-b7298b395094">


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

***Le schéma de la db est un croquis, il peut encore changer.***

<img width="892" alt="db" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/a2cc6ef6-f377-4765-8621-a3057f23b496">


Pour notre base de données, nous voudrions partir sur une base de données relationnelle.
Dans cette base de donnée, il y a une table avec les utilisateurs  qui contient les données personnelles de leurs comptes et une autre table avec les parties. Ces deux tables sont liées à une table joueur, car chaque joueur est lié à une partie et un utilisateur. chaque fois qu'une personne veut jouer à une partie, il doit créer un personnage puisque c'est à ce personnage que les points du joueur dans la partie sont liés. Ces joueurs sont liés à la table MissionActive où il y a toutes les missions à réaliser et déjà réalisée, l'état d'avancement des missions est lié à une table Status avec tous les états possible pour les missions. Cette table de MissionActive est lié à une autre table de Mission où il y aurait toutes les missions du jeu que ce soit les missions de base ou les missions créées par les joueurs. On y retrouve leur nom, leur description ainsi que leur nombre de points quel rapporté.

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

<img width="587" alt="front" src="https://github.com/Mosbah-El-Ajmi/GatherGame/assets/92804246/661d0101-5bf1-4286-b877-5b62a844a8ef">

Pour notre Front, le code est organisé dans plusieurs dossiers. 
Le dossier public contient les fichiers publics comme des images et logos utilisés pour l'URL du navigateur.
Dans le dossier src ou retrouve le code du front.
* Avec dans 'components' le code j de chaque page du site.
* Dans 'css' le code CSS de différentes pages.
* Dans 'font' les polices d'écriture utilisées sur tout le site.
* Dans 'images' on retrouve toutes les images utilisées pour les pages du site.
Et puis, on a les fichiers app js et CSS

## 3.2 Apparence

Page d’accueil :
![Adventure Assemble – Chromium](https://github.com/Mosbah-El-Ajmi/AdventureAssemble/assets/147056896/f5f9ea6d-32a8-4ede-b484-ced3cca1c63a)