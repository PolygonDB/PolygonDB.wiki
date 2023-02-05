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

	TestDatabase.Record("Company_Data", []byte(
		`{
			"Company_Name":"Mark Inc.", 
			"Company_Date_of_Creation": 1999,
			"Company_Employees":["Markipliar", "JewishLewish", "Linus_Tech_Tips"]
		}`))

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
    ],
    "Company_Data": {
        "Company_Name": "Mark Inc.",
        "Company_Date_of_Creation": 1999,
        "Company_Employees": [
            "Markipliar",
            "JewishLewish",
            "Linus_Tech_Tips"
        ]
    }
}
```

## Example 2
This one uses retrieve and search
```go
package main

import (
	"fmt"

	Polygon "github.com/JewishLewish/PolygonDB"
)

func main() {

	//Polygon.Get("name_of_database") will fetch you the database and give you a Polygon Object
	TestDatabase, _ := Polygon.Get("test2")

	//Now let's say I need to get some data. We can use retrieve and search to get our data back
	x := TestDatabase.Retrieve("Users.0.age")
	fmt.Print(x) //18

	fmt.Print("\n\n")

        //Now let's say there is data of a certain user but there are so much users in our database. Search can help speed this process.
	y := TestDatabase.Search("Users", []byte(`age:21`))
	if y != nil {
		//fmt.Print(y)
		//map[Index:1 Value:map[age:21 name:Mitch]]
		fmt.Print(y["Index"], "\n")
		fmt.Print(y["Value"])
	}

	//if the search function fails to find anything, it returns as a nil.
}
```