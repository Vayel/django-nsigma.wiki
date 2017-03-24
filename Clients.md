Ce module permet de gérer les clients de Nsigma. Il sera principalement utilisé par la Prospection et le Directeur Commercial.

## Company

Représente une entreprise quelconque, pas nécessairement une avec laquelle nous avons une étude.

Attribut | Commentaire
---------|------------
Name | Le nom de l'entreprise.
Slug | Un identifiant textuel pour l'entreprise. Utilisé notamment dans la référence des documents d'étude. Ce champ est rempli automatiquement, mais quand le nom de l'entreprise est long, vous pouvez éditer le champ pour raccourcir le slug (par exemple, "uff" au lieu de "union-financiere-de-france").
Origin | Comment nous avons été mis en contact avec l'entreprise.
Sector | Le domaine de l'entreprise (code APE).
Type | Le type de l'entreprise (startup, grand groupe...).
Site | L'url du site web de l'entreprise.

## Client

Représente une personne travaillant avec nous au travers d'une entreprise. Attention, un objet `Client` ne désigne pas de manière unique une personne physique. Par exemple, si Mr. X a deux études avec nous, une pour l'entreprise A, l'autre pour l'entreprise B, nous créerons deux objets `Client`, chacun faisant par contre référence au même `User` (cf. page [Authentification](Authentification)).

Attribut | Commentaire
---------|------------
User | La personne physique correspondant au client.
Company | L'entreprise au travers de laquelle la personne travaille avec nous.
Email | L'adresse email de la personne dans l'entreprise (et non pas son adresse personnelle, sauf bien sûr si le client n'a pas d'adresse professionnelle).
Position | Le poste du client dans l'entreprise.
Street | La rue de l'adresse où travaille le client.
Postcode | Le code postal.
City | La ville.
Phone number | Numéro de téléphone du client dans l'entreprise (même remarque que pour l'adresse email).

L'adresse postale est rattachée au client et non à l'entreprise puisque cette dernière peut avoir des bureaux dans des villes différentes. Il est donc possible d'être en relation avec deux clients de la même entreprise ne travaillant pas au même endroit.