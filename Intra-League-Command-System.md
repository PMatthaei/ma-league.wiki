## Commands

Shared player with id `origin_pid` requests to update his learner
```
{
    "command": {
        "type": "update",
        "origin_pid": 0,
        "resource": "learner",
        "data": {} // Learner object
    }
}
```
Shared player with id `origin_pid` requests the learner of a shared player with the id from the data object.
```
{
    "command": {
        "type": "get",
        "origin_pid": 0,
        "resource": "learner",
        "data": {} // ID of the desired Learner
    }
}
```

Shared player with id `origin_pid` requests to submit a result into the payoff matrix.
```
{
    "command": {
        "type": "post",
        "origin_pid": 0,
        "resource": "payoff",
        "data": {} // Result to post into Payoff matrix
    }
}
```

Shared player with id `origin_pid` requests to close his play process
```
{
    "command": {
        "type": "close",
        "origin_pid": 0,
    }
}
```