# MCD Rythm Tree

## Level
```json
{
    "id": [id],
    "name": [string],
    "difficulty": [string],
    "music": {
        "id": [id],
        "name": [string],
        "duration": [ms],
        "src": [string],
        "bpm": [number],
        "start_offset": [ms]
    },
    "sequence": [
        {
            "time": [ms], 
            "key": [key_code],
            "duration": [ms]
        },
        {
            ...
        }
    ],
    "textures": {
        "tree": [string], 
        "platform": [string]
    },
    "creator": {
        "id": [id],
        "name": [string]
    },
    "hardcore": [boolean]
}
```
## Replay
```json
{
    "level":{
        "id": [id],
        "name": [string],
        "difficulty": [string],
        "music": {
            "id": [id],
            "name": [string],
            "duration": [ms]
        },
        "creator": {
            "id": [id],
            "name": [string]
        },
    },
    "players":{
        "idJoueur1":{
            "id": [id],
            "name": [string],
            "character": [string],
            "sequence": [
                {
                    "time": [ms],
                    "key": [keyCode],
                    "duration": [ms]
                },
                {
                    ...
                }
            ]
        },
        "idJoueur2":{
            ...
        }
    }
}
```