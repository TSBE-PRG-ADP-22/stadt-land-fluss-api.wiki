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
**UserRound**
```json
{
    "user": {} # user object
    "answers": [
         {} # answer object
    ]
}
```
**Answer**
```json
{
    "key": "string", # string
    "answer": "string", # string
    "downvotes": 0 # number, amounts of people downvoting the answer to be invalid
}
```