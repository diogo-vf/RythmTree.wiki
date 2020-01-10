# WebSocket
## Action examples
actions from client (request)
```javascript
//example of a "post" type request to create a level
{
    action: "addLevel",
    data: {
        name: "level bien nul"
        ...
    },
    auth: {username: "jojo", wsToken: "47b32080-6619-48b0-aedd-287cb3a1dbbc"},
    requestId: "474a7d49-d661-4e94-9652-7fc68ab163eb"
}
```
```javascript
//example of a "GET" type request to get a level
{
    action: "getLevel",
    data: {
        id: "cf481dfc-0c44-4840-998d-344f8cb8a24a"
    },
    auth: {username: "jojo", wsToken: "47b32080-6619-48b0-aedd-287cb3a1dbbc"},
    requestId: "2cbbb190-f053-4f82-9d8d-260b50484590"
}
```
action from client (no request)
```javascript
//example of an action sent by the client when the player makes a mistake
{
    action: "playerMistake",
    data: {
        sequenceIndex: 456
    },
    auth: {username: "jojo", wsToken: "47b32080-6619-48b0-aedd-287cb3a1dbbc"},
}
```

actions from server (request)
```javascript
//example of a data return for any request
{
    action: "returnData",
    requestId: "2cbbb190-f053-4f82-9d8d-260b50484590",
    data: {
        id: "89de9e93-77af-4ecc-8845-baa7ea13e68b",
        name: "mon niveau nul",
        ...
    }
}
```
```javascript
//example of a data return error for any request
{
    action: "errorData",
    requestId: "2cbbb190-f053-4f82-9d8d-260b50484590",
    data: {
        errorMsg: "oh no"
    }
}
```
actions from server (no request)
```javascript
//example of an action sent by the server
{
    action: "gameStart",
    data:{
        absoluteTimeStamp: 1578651502
    }
}
```