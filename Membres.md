Ce module gère les membres de Nsigma, notamment les inscriptions. Il sera principalement utilisé par le Secrétaire Général et le Vice-Président.

## Member

Attribut | Commentaire
---------|------------
User | Référence à l'objet représentant la personne physique. Le champ `username` de cet objet doit être le login Imag (il sera utilisé par exemple dans les références des documents d'étude). L'adresse mail est obligatoire.
Phone number | Numéro de téléphone. Obligatoire.
Street | Nom de la rue où le membre habite.
Postcode | Code postal.
City | Ville.

## Registration

Représente une inscription d'un membre. Si une personne s'inscrit trois fois, trois objets seront créés.

Attribut | Commentaire
---------|------------
Member | Référence au membre inscrit.
Date | Date d'inscription.
Foreigner | Indique si la personne est étrangère.
Documents | Un ensemble de références à des documents d'inscription (carte d'identité par exemple).
Validated | Indique si l'inscription a été validée (pour préparer l'audit notamment).

## Registration document

Représente un document rattaché à une inscription. Un document peut appartenir à plusieurs inscriptions (par exemple, la carte d'identité ne change probablement pas d'une année sur l'autre). Chaque document est déjà rattaché à une inscription via le champ `documents` de l'objet `Registration` et ne comporte donc pas lui-même de champ `registration`.

Attribut | Commentaire
---------|------------
Name | Le nom du document.
File | Le fichier représentant le document (par exemple, une photographie de la carte d'identité).
Member | Le membre auquel appartient ce document.

## Bank document

Représente un document utile à la trésorerie, par exemple un RIB.

Attribut | Commentaire
---------|------------
Name | Le nom du document.
File | Le fichier représentant le document (par exemple, une photographie de la carte d'identité).
Member | Le membre auquel appartient ce document.

## Department

Représente les pôles de Nsigma. Avoir un tel type d'objets permet de rattacher les membres à des pôles et ne pas seulement avoir une liste de personnes identiques. Par exemple, ce champ permettrait de savoir que tel client a été DC de Nsigma telle année.

Attribut | Commentaire
---------|------------
Name | Le nom du pôle.

## Department Membership

Il ne s'agit pas à proprement parler d'un objet, mais d'une relation entre un membre et un pôle. On peut uniquement le créer sur la page de création ou d'édition d'un membre.

Attribut | Commentaire
---------|------------
Department | La référence au pôle.
Job | Le rôle du membre dans le pôle (par exemple, CT dans le pôle RH).