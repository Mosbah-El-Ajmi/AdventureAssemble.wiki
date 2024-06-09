# Authentification

On demande à l'utilisateur son nom, prénom et mot de passe pour se connecter. Si le nom prénom et le hash du mot de passe correspond à ce qu'il y a dans la base de donnée alors son navigateur reçoit un token d'authentification (voir section en dessous) et il est redirigé vers une page pour choisir une partie.

# Sécurisation des APIs avec des tokens JTW

Les routes de l'API demandent toutes un token d'authentification, sauf celle pour se connecter et celle pour s'inscrire. Le token est vérifié et seulement si il est valide on procède à la requête. Sinon la méthode renvoie un code d'erreur.

![aaz](https://github.com/Mosbah-El-Ajmi/GatherGame/assets/147056896/844dd79b-5b1f-4f58-944c-bc1d072f9b6e)

Les tokens sont valides pendant une heure.

# Hash des mots de passe

Seul un hash des mots de passe est stocké dans la base de donnée. L'algorithme utilisé est sha512.

![aazz](https://github.com/Mosbah-El-Ajmi/GatherGame/assets/147056896/2d61db57-086b-46aa-99cb-51804731bb6f)

On ajoute aussi un salt au mot de passe pour protéger des attaques par dictionnaire. On applique la même fonction lors de la création du mot de passe et pour comparer celui entré par l'utilisateur à la base de donnée.

Exemple, dans la base de donnée :

![aaazz](https://github.com/Mosbah-El-Ajmi/GatherGame/assets/147056896/92ecfb72-28f2-41ad-a723-1d6b4adc155e)

# Mise en place de HTTPS

Sur notre site web, nous avons mis en place le protocole HTTPS pour assurer la sécurité des échanges de données, tant pour le frontend que pour le backend. Cette mise à jour a été réalisée grâce à Certbot, un outil qui simplifie l'obtention et la gestion des certificats de sécurité. Nous avons également dû sécuriser le backend en HTTPS pour permettre au frontend de communiquer avec lui sans problème, une exigence de Certbot pour assurer une sécurité complète. Ce système garantit que les informations de nos visiteurs sont cryptées et sécurisées lorsqu'elles transitent sur Internet.