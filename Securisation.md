# Authentification

On demande à l'utilisateur son nom, prénom et mot de passe pour se connecter. Si le nom prénom et le hash du mot de passe correspond à ce qu'il y a dans la base de donnée alors son navigateur reçoit un token d'authentification (voir section en dessous) et il est redirigé vers une page pour choisir une partie.

# Sécurisation des APIs avec des tokens JTW

Les routes de l'API demandent toutes un token d'authentification, sauf celle pour se connecter et celle pour s'inscrire. Le token est vérifié et seulement si il est valide on procède à la requête. Sinon la méthode renvoie un code d'erreur.

![aaz](https://github.com/Mosbah-El-Ajmi/GatherGame/assets/147056896/844dd79b-5b1f-4f58-944c-bc1d072f9b6e)

Les tokens sont valides pendant une heure.

# Hash des mots de passe