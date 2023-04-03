The following code examples represent actual data generously shared by users of PolygonDB.

# Example 1
This is the data that a company collects per user

```json
{
  "data" : {
      "_id": "642b2f999869d759f256f4db",
      "index": 0,
      "guid": "9bc0bde6-f4dd-4824-8bda-e5cb5e78d766",
      "isActive": true,
      "balance": 2246.67,
      "picture": "http://placehold.it/32x32",
      "age": 26,
      "eyeColor": "brown",
      "name": "Cash Clayton",
      "gender": "male",
      "company": "COMBOT",
      "address": "917 Church Avenue, Irwin, Ohio, 7943",
      "registered": "2022-04-02T03:29:35 +07:00",
      "latitude": -8.058594,
      "longitude": -8.208336,
      "tags": [
        "irure",
        "laboris",
        "sint",
        "consectetur",
        "laboris",
        "ut",
        "cillum"
      ],
      "friends": [
        {
          "name": "Gail Carey",
          "client":true
        },
        {
          "name": "Foley Woods",
          "client":false
        },
        {
          "name": "Stephanie Mayer",
          "client":true
        }
      ],
      "greeting": "Hello, Cash Clayton! You have 2 unread messages.",
      "favoriteFruit": "strawberry"
    }
  }
```
Python code (example)
```python
import json
from websocket import create_connection
import time

ws = create_connection("ws://localhost:25565/ws")

#Retrieves Name
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.name',
        'action' : 'retrieve',
    }
))
print("The client's name is" + json.loads(ws.recv()))

#Retrieves Age
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.age',
        'action' : 'retrieve',
    }
))
print("The client's age is " + str(json.loads(ws.recv())))

#Now let's assume he paid $50 for an item
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.balance',
        'action' : 'retrieve',
    }
))
balance = json.loads(ws.recv())

if balance > 50:
    balance = balance - 50
    print("New balance is:", balance)
else:
    print("You do not have enough funds")


#Now let's record some data
#Let's change his balance and add more details to his company
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.balance',
        'action' : 'record',
        'value' : balance
    }
))
print(json.loads(ws.recv())) #Should print either "Success" or "Failure"

#Let's add more details about his company
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.company',
        'action' : 'record',
        'value' : {"CompanyName":"COMBOT", "Years_of_Service": 1962, "Workers":["Mike", "Tite"]}
    }
))
print(json.loads(ws.recv())) 

#Let's remove 'favoriteFruit' since our company no longer wants to collect that data
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.favoriteFruit',
        'action' : 'remove'
    }
))
print(json.loads(ws.recv())) 

#Now let's work with search and append. As of recently, Foley Woods changed his name to Michael.
ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.friends',
        'action' : 'search',
        'value' : 'name:Foley Woods'
    }
    ))
person = json.loads(ws.recv())
print(person)
if person == "Cannot find value":
    SystemExit #We cannot find person to stop the code
else:
    ws.send(json.dumps(
        {
            'password': 'Better_Password', 
            'dbname': 'ExampleDB',
            'location' :'data.friends.{index}.name'.format(index=person["Index"]),
            'action' : 'record',
            'value' : 'Mike Woods'
        }
    ))

#As of recent news, our client has became friends with a person by the name of "Carson Sudo"
#In addition, he is a client of ours!

ws.send(json.dumps(
    {
        'password': 'Better_Password', 
        'dbname': 'ExampleDB',
        'location' :'data.friends',
        'action' : 'append',
        'value' : {"name":"Carson Sudo", "client":True}
    }
))
print(json.loads(ws.recv())) #{"Status":"Success"}
```

Updated json data:
```json
{
    "data": {
        "address": "917 Church Avenue, Irwin, Ohio, 7943",
        "index": 0,
        "gender": "male",
        "about": "Id non et labore aute pariatur sunt. Culpa cupidatat commodo aliqua officia irure do occaecat fugiat veniam eiusmod ipsum ad. Exercitation amet sit ad tempor commodo in aliquip minim. Veniam adipisicing sit aute laboris aute excepteur nostrud amet cupidatat culpa aliquip do. Ad tempor non esse nisi tempor ea officia.\r\n",
        "registered": "2022-04-02T03:29:35 +07:00",
        "_id": "642b2f999869d759f256f4db",
        "tags": [
            "irure",
            "laboris",
            "sint",
            "consectetur",
            "laboris",
            "ut",
            "cillum"
        ],
        "guid": "9bc0bde6-f4dd-4824-8bda-e5cb5e78d766",
        "longitude": -8.208336,
        "latitude": -8.058594,
        "friends": [
            {
                "name": "Gail Carey",
                "client": true
            },
            {
                "name": "Mike Woods",
                "client": false
            },
            {
                "name": "Stephanie Mayer",
                "client": true
            },
            {
                "name": "Carson Sudo",
                "client": true
            }
        ],
        "greeting": "Hello, Cash Clayton! You have 2 unread messages.",
        "balance": 2196.67,
        "name": "Cash Clayton",
        "isActive": true,
        "eyeColor": "brown",
        "age": 26,
        "company": {
            "Workers": [
                "Mike",
                "Tite"
            ],
            "CompanyName": "COMBOT",
            "Years_of_Service": 1962
        },
        "picture": "http://placehold.it/32x32"
    }
}
```