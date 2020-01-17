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


# Exemple des données reçues

```ruby
#GET
{
    action: "get",
    collection_name: "level"
    data: {
        id: "cf481dfc-0c44-4840-998d-344f8cb8a24a"
    },
}
```

```ruby
#ADD
{
    action: "add",
    collection_name: "level"
    data: {
        "name": [string],
        "difficulty": [string],
        "hardcore": [boolean],
        "music": {
            "id": [id],
            "name": [string],
            "duration": [ms],
        },
        "sequence": {
            "id": [id]
        },
        "textures": {
            "tree": [string], 
            "platform": [string]
        },
        "creator": {
            "id": [id],
            "name": [string]
        }
    },
}
```

```ruby
#Update
{
    action: "update",
    collection_name: "player"
    data: {
        id: "cf481dfc-0c44-4840-998d-344f8cb8a24a"
        name: "Ogoid"
    },
}
```

```ruby
#DELETE
{
    action: "delete",
    collection_name: "level"
    data: {
        id: "cf481dfc-0c44-4840-998d-344f8cb8a24a"
    },
}
```