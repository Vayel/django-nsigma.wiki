## User

Un objet `User` représente de manière unique une personne physique. Il ne faut pas créer de `User` seul, seulement y faire référence depuis un autre objet (par exemple, un membre de Nsigma fait référence à une personne, tout comme un client).

Un `User` comporte les attributs suivants : 

Attribut | Commentaire
---------|-------------
First name | Son prénom
Last name | Son nom de famille
Username | Pour les étudiants, le login Ensimag, pour les autres (les clients par exemple), peu importe. Garder toutefois en tête que cet identifiant sera potentiellement utilisé par la suite comme login pour se connecter à un compte (par exemple, si on fournit une interface au client pour gérer ses études avec nous). Il faut donc qu'il ait un minimum de sens (par exemple : `prénom_nom`).
Email address | L'adresse mail correspondant à la personne physique, de préférence l'adresse personnelle.
Password | L'outil impose qu'un mot de passe soit fourni, mais comme nous n'en avons pas usage pour l'instant (**sauf** pour les personnes ayant accès à l'interface d'administration), mettre ce que vous voulez.

## Group

Les groupes permettent de gérer les permissions (qui a le droit d'insérer un client dans la base par exemple). Pour l'instant, ils sont inutilisés.