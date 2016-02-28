All messages should have this base data, and should be stringified json

type can be any of 'register', 'set_alarm', 'deactivate_alarm', 'unregister', 'server_response'
```{'type': 'register'}```

'server_response' type messages will have
```{
    'isSuccessful': true/false,
}```