# Object Extension Methods
The following extension methods for objects are provided:

## bool IsSame(T obj)
This method returns true if the provided object variable and the current object variable (*this*) refer to the same object in memory.  The method compares hashes and property values. Example:
```C#
[Test]
public void TestSameObjectInMemory() {
    Person p1 = new Person("Bob", "Jones");
    Person p2 = p1; //assign p2 to point to p1 (same object in memory)
    Assert.True(p1.IsSame(p2)); 
}
```

## bool IsEqual(T obj)
This method returns true if the provided object variable and the current object variable (*this*) have the same property values. NOTE: this is a **deep** comparison.  Example:
```C#
[Test]
public void TestEqualObjects() {
    Person p1 = new Person("Bob", "Jones");
    Person p2 = new Person("Bob", "Jones");
    Assert.False(p1.IsSame(p2));
    Assert.True(p1.IsEqual(p2));
}
```

## bool IsEqual(T obj, string[] pathsToIgnore)
This method returns true if the provided object variable and the current object variable (*this*) have the same property values, ignoring all properties at the provided JSON paths.  Example:
```C#
[Test]
public void TestEqualObjectsIgnoringSelectedProperties() {
    Person p1 = new Person(1, "Bob", "Jones");
    Person p2 = new Person(2, "Bob", "Jones");
    Assert.False(p1.IsEqual(p2));
    Assert.True(p1.IsEqual(p2, new string[] { "ID" })); //ignore ID
}
```

## string ToJsonString()
This method serializes an object to a JSON string.  Example:
```C#
[Test]
public void TestToJsonString() {
    string expectedJson =
        @"{
         ""ID"": 0,
         ""FirstName"": ""David"",
         ""LastName"": ""Parks""
        }";
    expectedJson = JToken.Parse(expectedJson).ToString(Formatting.Indented);
    Person p1 = new Person("David", "Parks");
    string actualJson = p1.ToJsonString();
    Assert.AreEqual(expectedJson, actualJson);
}

```

## T FromJsonString<T>(string json)
This method creates a new object of type **T** by deserializing the provided JSON string.  When called from an object constructor, this method provides a convenient way to load an object with properties.  Example:
```C#
[Test]
public void TestFromJsonString() {
    string json =
        @"{
         ""FirstName"": ""David"",
         ""LastName"": ""Parks""
        }";
    var p1 = new Person().FromJsonString(json);
    Person p2 = new Person("David", "Parks");
    Assert.True(p1.IsEqual(p2));
}
```

## T FromJsonPath<T>(string filePath, string objectPath)
This method creates a new object of type **T** by deserializing a JSON object or array in the provided JSON file at the provided path.  When called from an object constructor, this method provides a convenient way to load an object with properties.  NOTE: you can use "\" or "/" instead of "." in the objectPath.  Example:
```C#
[Test]
public void TestFromJsonPath2() {
    var p1 = new Person().FromJsonPath(@"DavidParks.json", "Contact");
    Person p2 = new Person("Jill", "Parks");
    Assert.True(p1.IsEqual(p2));
}
```

## T FromJsonPath<T>(string jsonFileObjectPath)
This method is equivalent to the above method, but it combines the filePath and objectPath into a single expression.  Note that you can use a backslash or forward slash instead of period in the objectPath. Example:
```C#
[Test]
public void TestFromJsonPath3() {
    var p1 = new Person().FromJsonPath(@"DavidParks.json\Contact");
    Person p2 = new Person("Jill", "Parks");
    Assert.True(p1.IsEqual(p2));
}
```

## T FromJsonPath<T>(JToken jtoken, string jsonPath)
This method creates a new object of type **T** by deserializing a JSON object or array at the provided path in the provided JToken object.  When called from an object constructor, this method provides a convenient way to load an object with properties.  Example:
```C#
[Test]
public void TestFromJsonPath1() {
    string json =
       @"{
         ""FirstName"": ""David"",
         ""LastName"": ""Parks"",
         ""Contact"": {
             ""FirstName"": ""Jill"",
             ""LastName"": ""Parks""
            }
        }";
    var jtoken = JToken.Parse(json);
    var p1 = new Person().FromJsonPath(jtoken, "Contact");
    Person p2 = new Person("Jill", "Parks");
    Assert.True(p1.IsEqual(p2));
}
```

