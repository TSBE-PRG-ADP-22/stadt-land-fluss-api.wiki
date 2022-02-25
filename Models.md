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
    "id": "string" # string
    "admin": true # bool
    "name": "string" # string
}
```
**Round**
```json
{
    "user": "string" # string, user id
    "answers": [
         {} # answer object
    ]
}
```
**Answer**
```json
{
    "key": "string" # string,
    "answer": "string" # string,
    "valid": true # boolean
}
```