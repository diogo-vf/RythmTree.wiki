# CRUD MongoDB

> Toutes les informations envoyées ou reçues seront en JSON


> Toutes les méthodes retournent une valeur  `data.error`, afin de
> savoir si la requête a réussie ou échouée.

## SELECT

- méthode qui sélectionne tout

- méthode qui sélectionne avec un id (`data.id`)

## INSERT

- méthode qui insére les données, si une erreur d'insersion, return "500"

## DELETE

- méthode qui éfface les données grace à un nom de table et un id.

## UPDATE

- méthode qui met à jour grâce à une table et un id