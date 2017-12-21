The Json class provides a simple wrapper around a Json.NET JToken and a fluent API for working with JSON and objects.

# Setup
The package can be added to your .NET Core 2 project by adding the following element to the .csproj file of a unit test class:
```XML
  <ItemGroup>
    <PackageReference Include="EDennis.NetCoreTestingUtilities" Version="2.1.0.0" />
    ...
  </ItemGroup>
```
Afterward, the package can be imported into a test class as such:
```C#
using EDennis.NetCoreTestingUtilities.Json;
```

# Json Methods
## public Json FromObject(Object obj)
This method builds a Json object from another object.  This method contributes to the Fluent API of the Json class. Example:

```C#
[Fact]
public void TestFromObject() {
    var p = new Person {
        FirstName = "Bob",
        LastName = "Barker"
    };

    var jsonObj = new Json().FromObject(p);
    var firstName = jsonObj.JToken.SelectToken("FirstName").ToString();
    var lastName = jsonObj.JToken.SelectToken("LastName").ToString();

    Assert.Equal("Bob", firstName);
    Assert.Equal("Barker", lastName);
}
```

## public Json FromString(string json)
This method builds a Json object from a JSON string.  This method contributes to the Fluent API of the Json class. Example:

```C#
[Fact]
public void TestFromString() {

    var json = File.ReadAllText("bob.json");

    var jsonObj = new Json().FromString(json);
    var firstName = jsonObj.JToken.SelectToken("FirstName").ToString();
    var lastName = jsonObj.JToken.SelectToken("LastName").ToString();

    Assert.Equal("Bob", firstName);
    Assert.Equal("Barker", lastName);
}
```

```JSON
{
  "_comment": "bob.json"
  "FirstName": "Bob",
  "LastName": "Barker"
}
```

## public Json FromPath(string filePath, string objectPath)
This method builds a Json object from a file and a JSON path expression (objectPath).  This method contributes to the Fluent API of the Json class. Example:

```C#
[Fact]
public void TestFromPath1() {

    var json = File.ReadAllText("bob2.json");

    var firstName = new Json().FromPath("bob2.json","FirstName").ToString();
    var city = new Json().FromPath("bob2.json", "Address/City").ToString();

    Assert.Equal("Bob", firstName);
    Assert.Equal("Hartford", city);
}
```

```JSON
{
  "_comment": "bob2.json"
  "FirstName": "Bob",
  "LastName": "Barker",
  "Address": {
    "City": "Hartford",
    "State": "CT"
  }
}
```

## public Json FromPath(string jsonFileObjectPath)
This method builds a Json object from a combined file path and JSON path expression.  This method contributes to the Fluent API of the Json class. Example:

```C#
[Fact]
public void TestFromPath2() {

    var firstName = new Json().FromPath("bob2.json/FirstName").ToString();
    var city = new Json().FromPath("bob2.json/Address/City").ToString();

    Assert.Equal("Bob", firstName);
    Assert.Equal("Hartford", city);
}
```

## public Json FromPath(JToken jtoken, string objectPath)
This method builds a Json object from a Json.NET JToken and JSON path expression (objectPath).  This method contributes to the Fluent API of the Json class. Example:

```C#
[Fact]
public void TestFromPath3() {

    var p = new Person {
        FirstName = "Bob",
        LastName = "Barker"
    };

    var jtoken = new Json().FromObject(p).JToken;

    var firstName = new Json().FromPath(jtoken,"FirstName").ToString();
    var lastName = new Json().FromPath(jtoken, "LastName").ToString();

    Assert.Equal("Bob", firstName);
    Assert.Equal("Barker", lastName);
}
```

## public Json FromSql(string sqlForJsonFile, DbContext context)
This method builds a Json object by deserializing a JSON object or array from a SQL Server FOR JSON query.  This method contributes to the Fluent API of the Json class.  Example:

```C#
[Fact]
public void FromSql1() {
    using (var context = new JsonResultContext()) {
        var expectedJson = new Json().FromPath(@"01.json");
        var actualJson = new Json().FromSql(@"01.sql", context);

        Assert.Equal(expectedJson, actualJson);
    }
}
```

```JSON
{
  "_comment": "01.json"
  "persons": [
    {
      "ID": 1,
      "FirstName": "Bob",
      "LastName": "Jones",
      "DateOfBirth": "1980-01-23T00:00:00",
      "Skills": [
        {
          "Category": "Application Development",
          "Score": 3
        },
        {
          "Category": "Project Management",
          "Score": 3
        }
      ]
    },
    {
      "ID": 2,
      "FirstName": "Jill",
      "LastName": "Jones",
      "DateOfBirth": "1981-01-24T00:00:00",
      "Skills": [
        {
          "Category": "Application Development",
          "Score": 2
        },
        {
          "Category": "Project Management",
          "Score": 1
        }
      ]
    }
  ]
}
```

```SQL
-- 01.sql
declare @Person table (
	ID int,
	FirstName varchar(30),
	LastName varchar(30),
	DateOfBirth datetime
);
declare @Skill table (
	PersonID int,
	Category varchar(30),
	Score int
);

insert into @Person(ID,FirstName,LastName,DateOfBirth)
	values
		(1,'Bob','Jones','1980-01-23'),
		(2,'Jill','Jones','1981-01-24');

insert into @Skill(PersonID,Category,Score)
	values
		(1,'Application Development',3),
		(1,'Project Management',3),
		(2,'Application Development',2),
		(2,'Project Management',1);

declare @j varchar(max);
	set @j =
	(
		select ID,FirstName,LastName,DateOfBirth,
			(select  
				Category,Score
				from @Skill s
				where s.PersonID = p.ID
				for json path) Skills
			from @Person p
			for json path
	);

select @j [json];
```

## public Json FromSql(string sqlForJsonFile, string connectionString)
This method builds a Json object by deserializing a JSON object or array from a SQL Server FOR JSON query.  This method contributes to the Fluent API of the Json class.  Example:

```C#
[Fact]
public void FromSql2() {
    using (var context = new JsonResultContext()) {
        var expectedJson = new Json().FromPath(@"01.json");
        var actualJson = new Json().FromSql(@"01.sql", 
	        "Server=(localdb)\\mssqllocaldb;Database=tempdb;Trusted_Connection=True;");

        Assert.Equal(expectedJson, actualJson);
    }
}
```

## public Json Filter(string pathToRemove)
This method removes one or more nodes from a Json.NET JToken at the specified JSON Path.  Note that in addition to valid JSON Path expressions, this method will accept a simple property name and remove all instances of the property anywhere in the document tree.  This method contributes to the Fluent API of the Json class.  Example:

```C#
[Theory]
[InlineData("categoryFilter", "bookstore", "category")]
[InlineData("bookPriceOver10Filter", "bookstore", "$.store.book[?(@.price > 10)]")]
[InlineData("noBob", "persons", "$..[?(@.FirstName==\"Bob\")]")]
[InlineData("isbnAndBicycleFilter", "bookstore", "isbn", "bicycle")]
public void Filter(string expectedFile, string inputFile, params string[] filters) {
    using (var context = new JsonResultContext()) {
        var expectedJson = new Json().FromPath($"{expectedFile}.json");
        var actualJson = new Json().FromPath($"{inputFile}.json");

        foreach(string filter in filters)
            actualJson = actualJson.Filter(filter);
   
        Assert.Equal(expectedJson.ToString(), actualJson.ToString());
    }
}
```

## public T ToObject<T>() {
This method produces a deserialized object of type T from the underlying JToken.  This is a trivial wrapper around the Json.NET ToObject method.  Example:

```C#
[Fact]
public void TestToObject() {

    var expectedObject = new Person {
        FirstName = "Bob",
        LastName = "Barker"
    };

    var json = "{\"FirstName\":\"Bob\",\"LastName\":\"Barker\"}";
    var j = new Json().FromString(json);
    var actualObject = j.ToObject<Person>();

    Assert.Equal(expectedObject.FirstName, actualObject.FirstName);
    Assert.Equal(expectedObject.LastName, actualObject.LastName);

}
```

## public override string ToString()
ToString is overriden to return a formatted JSON string.

## public override bool Equals(object obj)
Equals is overriden to refer to return true if the current object and the comparison object serialize to equivalent JSON structures.