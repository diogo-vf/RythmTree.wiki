# MCD Rythm Tree

`id is an BSON's object of mongoDB`

## Players
```json
{
    "id": [id],
    "name": [string],
    "character": [string],
}
```

## Levels
```json
{
    "id": [id],
    "name": [string],
    "difficulty": [string],
    "hardcore": [Integer], // 0 or 1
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
    "sequences": [
        {
            "time": [ms], 
            "key": [key_code], //String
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
        "hardcore": [Integer], // 0 or 1 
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
