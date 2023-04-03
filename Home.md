# Polygon Database

## What is Polygon DB?
Polygon DB was designed to be similar in MongoDB. However, unlike MongoDB, it can allow for more flexibility and can be used on very small servers. In addition, Polygon has the ability to easily create databases each with their own password. In addition, PolygonDB takes advantage of concurrency and Ownership + Borrowing in order to maximize efficiency. 

## Installing PolygonDB
### Local (On Your PC / Device) - *Recommended for Developers*
1. Install Tools Needed:
* [https://go.dev/](https://go.dev/) - **Needed**
* [https://git-scm.com/downloads](https://git-scm.com/downloads) - **Not Necessarily but It's Easier**


2. Clone / Download the Code
Download the Zip (or ``git clone``) the code. 
If you are downloading via zip, extract the files onto a folder. 

3. Build it
Use the command ``go build``, this would compile the code into a .exe (or file appropriate to your CPU architecture / OS)

4. Adjust Settings.json and Database Folder. And you are ready to go.


### Onto Pterodactyl Server - *Easier*
1. Install / Copy the Json Pterodactyl Egg 
* [https://github.com/JewishLewish/PolygonDB/tree/main/pteroeggs](https://github.com/JewishLewish/PolygonDB/tree/main/pteroeggs)

2. Import the Pterodactyl Egg

3. You are done! The Ptero egg has it's own install script and everything to properly setup a server. In addition, supports arm64 and amd64 cpu.



## Using Polygon
There are four important tools when it comes to using Polygon. All four tools uses json.
* Record
* Retrieve
* Search
* Append

### Record
Record goes to a certain area and simply records it onto the json.
```py
    {
        'password': 'password_of_database', 
        'dbname': 'name_of_database',
        'location' :'location_in_json',
        'action' : 'record',
        'value':'value you want to record'
    }
```

Example.
```py
#Record the integer 5 
    {
        'password': 'Secret_Password', 
        'dbname': 'CatoDB',
        'location' :'rows.0.age',
        'action' : 'record',
        'value': 5
    }
```

### Retrieve
Where record places the value, retrieve can get the value. 
```py
    {
        'password': 'password_of_database', 
        'dbname': 'name_of_database',
        'location' :'location_in_json',
        'action' : 'retrieve'
    }
```

Example.
```py
#This goes into the rows (which is an array) and gets the first data and gets name (which is object)
    {
        'password': 'Secret_Password', 
        'dbname': 'CatoDB',
        'location' :'rows.0.name',
        'action' : 'retrieve'
    }
```

### Search
This tools is made for lists. Retrieve/record is made for certain points while search is made for finding a certain area in a list. 
```py
    {
        'password': 'password_of_database', 
        'dbname': 'name_of_database',
        'location' :'location_in_json', # <- Location that you are searching through
        'action' : 'search',
        'value':'variable:value' # <- Look at example for more details
    }
```

Ex. (Both Json and Code will be used)
Json Database
```json
{
	"rows": [
		{
			"age": 5,
			"name": "A"
		},
		{
			"age": 20,
			"name": "B"
		},
		{
			"age": 30,
			"name": "C"
		},
		{
			"age": 40,
			"name": "D"
		}

}
```

```py
    { # Websocket input
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows', #The area we are searching in is rows
        'action' : 'search',
        'value':'age:30' 
    }
# Take Note of Value. There are two parts to this. One part is the certain variable we are looking in while the 2nd part is the value of it.
# If you wanted to search through name then it would be: 'value':'name:"D"'
```

### Append
Similar to record but for lists. 

```py
    {
        'password': 'password_of_database', 
        'dbname': 'name_of_database',
        'location' :'location_in_json', #preferable lists.
        'action' : 'append',
        'value':'input'
    }
```

Example.
```py
    {
        'password': 'Better_Password', 
        'dbname': 'CatoDB',
        'location' :'rows',
        'action' : 'append',
        'value':{"age": 40,"name": "D"}
    }
#Take note of value. It allows you to put everything instead one at a time. 
```


## Terminal
Polygon has a built-in terminal that helps make things easier.
```
====Polygon Terminal====
help                                            This displays all the possible executable lines for Polygon
create_database (name) (password)               This will create a database for you with name and password
setup                                           Creates settings.json for you
resync (name)                                   Re-syncs a database. For Manual Editing of a database
encrypt (name)                                  Encrypts a database
decrypt (name)                                  Decrypts a database
chpassword (name)                               Change password to a database
lock (passcode)                                 Locks the Terminal and Clears Screen
unlock (passcode)                               Unlocks Terminal
========================
```
It helps make certain tasks easier. 