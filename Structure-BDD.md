# MCD Rythm Tree

## Level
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

## Sequences
```JSON
{
    "id": [id],
    "sequence": [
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

## Music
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
