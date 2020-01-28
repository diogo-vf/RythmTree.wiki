# MCD Rythm Tree

`les id sont ceux générés par mongoDB`

## Levels
```json
{
    "id": [id],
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
}
```

## Musics
```JSON
{
    "id": [id],
    "name": [string],
    "duration": [ms],
    "src": [string],
    "bpm": [number],
    "start_offset": [ms]
}
```

## Sequence
```JSON
{
    "id": [id],
    "sequence_array": [
        {
            "time": [ms], 
            "key": [key_code],
            "duration": [ms]
        }
    ],
    "player": {
        "id": [id],
        "name": [string],
        "character": [string],
    }
}
```
## Replay
```json
{
    "level":{
        "id": [id],
        "name": [string],
        "difficulty": [string],
        "hardcore": [boolean],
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
    "sequences": [
        {
            "id": [id],
            "player": {
                "id": [id],
                "name": [string],
                "character": [string],
            }
        },        
        {
            "id": [id],
            "player": {
                "id": [id],
                "name": [string],
                "character": [string],
            }
        }
    ]
}
```

## Player
```json
{
    "id": [id],
    "name": [string],
    "character": [string]
}
```
