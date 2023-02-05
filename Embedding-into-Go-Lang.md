## Using it in Go Lang
To use Polygon in the Go Code, make sure you first: ``go get "github.com/JewishLewish/PolygonDB"``
The advantage of using it like a package overall than a standalone executable is that it makes the process much faster without using websockets.

## Examples
```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"

	Polygon "github.com/JewishLewish/PolygonDB"
)

func main() {
	if _, err := os.Stat("databases/test2"); os.IsNotExist(err) {
		makePolygon()
	}

	//Polygon.Get("name_of_database") will fetch you the database and give you a Polygon Object
	TestDatabase, _ := Polygon.Get("test2")

	//Now let's make code where I ask you for your name and your responses will be placed on the database.
	reader := bufio.NewReader(os.Stdin)

	for {
		//Ask for Name and Age
		fmt.Print("Enter your name: ")
		name, _ := reader.ReadString('\n')
		name = strings.TrimSpace(name)

		fmt.Print("What is your age: ")
		age, _ := reader.ReadString('\n')
		age = strings.TrimSpace(age)

		//Append Data
		//You don't need to space it out, it will auto indent in the code.
		TestDatabase.Append("Users", []byte(
			`{
				"name": "`+name+`",
				"age":`+age+`
			}`))
	}

}

func makePolygon() {
	//Polygon.Create("name_of_database", "password")
	//This will create a database for you
	_ = Polygon.Create("test2", "test")
}
```

If we were to run this command:
```
Enter your name: Mike
What is your age: 18
Enter your name: Mitch
What is your age: 21
```
The database will update:
```json
{
    "Example": "Hello world",
    "Users": [
        {
            "age": 18,
            "name": "Mike"
        },
        {
            "name": "Mitch",
            "age": 21
        }
    ]
}
```
