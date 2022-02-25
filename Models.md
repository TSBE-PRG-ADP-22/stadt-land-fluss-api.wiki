**Lobby**
```json
{
    "id": "string", # string
    "categories": [ # array of strings
        "string"
    ],
    "rounds": 5, # number
    "timelimit": 0 # number, in seconds, if null there is no limit
    "users": [
        {} # user object
    ]
}
```
**User**
```json
{
    "admin": true # bool
    "name": "string" # string
}
```