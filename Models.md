**Lobby**
```json
{
    "id": "string", # string
    "categories": [ 
        {} # category object
    ],
    "rounds": 5, # number
    "timelimit": 0, # number, in seconds, if null there is no limit
    "users": [
        {} # user object
    ],
    "status": 0 # status enum
}
```
**Category**
```json
{
    "name": "string", # string
}
```
**Status (enum)**
```
[
    0: Pending,
    1: InProgress,
    2: Finished
]
```
**User**
```json
{
    "id": "string", # string
    "admin": true, # bool
    "name": "string" # string
}
```
**Answer**
```json
{
    "key": "string", # string (round letter)
    "answer": "string", # string
    "downvotes": 0 # number, amounts of people downvoting the answer to be invalid (read only),
    "category": {} # category object
}
```
**Ranking**
```json
{
    "rankings": [
        {} # rank objects, sorted by rank (1st is index 0, second is index 1 etc...)
    ]
}
```
**Rank**
```json
{
    "user": {}, # user object
    "points": 0 # total points of the user
}
```
**UserRound**
```json
{
    "user": {}, # user object
    "answers": [
         {} # answer object
     ]
}
```