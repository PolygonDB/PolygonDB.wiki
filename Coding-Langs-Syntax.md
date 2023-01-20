# Python
```python
import json
from websocket import create_connection


ws = create_connection("ws://localhost:8000/ws")

ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows.0.name',
        'action' : 'retrieve'
    }
))
print(json.loads(ws.recv()))

ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows.0.age',
        'action' : 'record',
        'value':'5'
    }
))
print(json.loads(ws.recv()))

ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows',
        'action' : 'search',
        'value':'age:30'
    }
))
print(json.loads(ws.recv()))

ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows',
        'action' : 'append',
        'value':'{"age": 40,"name": "D"}'
    }
))
print(json.loads(ws.recv()))
```
# NodeJS
```javascript
const WebSocket = require('ws');

const ws = new WebSocket('ws://0.0.0.0:8000/ws');

ws.on('open', () => {
  ws.send(JSON.stringify({
    password: 'Better_Password',
    dbname: 'CatoDB',
    location: 'rows.0.name',
    action: 'retrieve'
  }));

  ws.send(JSON.stringify({
    password: 'Better_Password',
    dbname: 'CatoDB',
    location: 'rows.0.age',
    action: 'record',
    value: '5'
  }));

  ws.send(JSON.stringify({
    password: 'Better_Password',
    dbname: 'CatoDB',
    location: 'rows',
    action: 'search',
    value: 'age:30'
  }));

  ws.send(JSON.stringify({
    password: 'Better_Password',
    dbname: 'CatoDB',
    location: 'rows',
    action: 'append',
    value: '{"age": 40,"name": "D"}'
  }));

});

ws.on('message', (data) => {
    console.log(JSON.parse(data));
  });
```