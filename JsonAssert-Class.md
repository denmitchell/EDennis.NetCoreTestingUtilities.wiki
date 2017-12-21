# Overview
A JsonAssert Class is provided with an static, overloaded ExecuteTest method that reads in a test case from a JSON file in a specific test folder/subfolder and executes the test case.  *This method makes numerous assumptions about the format of the JSON file and its location.*  When these assumptions are met, the C# code needed to invoke the method from a test class is minimal.  Here are the assumptions:
* The method under test is an instance method, not a static method.
* The JSON file consists of a single JSON object whose property names (except for one) exactly match the parameter names for the method under test.
* The expected return value for the test case is represented by a "returns" property in the JSON file.
* All data within the JSON file reflect properly serialized values, which are parseable by Json.NET.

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

# JsonAssert Methods
## static void ExecuteTest<T>(T obj, string testCase)

This method accepts an instantiated object (obj) and a file name excluding folder and extension(testCase) as parameters.  It throws a JsonAssertException if the test case fails.    This method makes some additional assumptions:

* The JSON test case must be placed in a subfolder whose name is the same as the *method* to be tested.
* The method subfolder must be placed in a top-level folder whose name is the same as the name of the *class* to be tested.
* The JSON file has a .json extension.

Example:

```json
{
  "persons": [
    {
      "FirstName": "David",
      "LastName": "Parks",
      "DateOfBirth": "1987-06-29"
    },
    {
      "FirstName": "Johnny",
      "LastName": "Sandoval",
      "DateOfBirth": "2014-12-06"
    }
  ],
  "returns":     {
      "FirstName": "Johnny",
      "LastName": "Sandoval",
      "DateOfBirth": "2014-12-06"
    }
}
```

```C#
/// <summary>
/// Assumes the PersonManager class has an instance method
/// called Youngest and that for each of the provided testCase 
/// values in the range (1-2), there is a properly formatted
/// JSON file residing in the right folder and subfolder
/// (e.g., "PersonManager\Youngest\01.json")
/// </summary>
/// <param name="testCase">The name of the test case</param>
[Test]
public void Youngest([Range(1, 2)] int testCase) {
    JsonAssert.ExecuteTest(new PersonManager(), testCase.ToString("D2"));
}
```

## static void ExecuteTest<T>(T obj, string filePath, string methodName, string testCase)

This method is the same as the previous method, but it allows the caller to explicitly set
the file path and the name of the method under test. 
