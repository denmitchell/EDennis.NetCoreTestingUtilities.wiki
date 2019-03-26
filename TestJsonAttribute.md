Especially when the developer needs to create a large number of test cases, the organization/management of these test cases can be daunting.  And while it is possible to hard-code test input parameters and expected values, this practice often leads to substantial lines of code in unit/integration tests.

To keep unit/integration tests as streamlined as possible, the developer should externalize the test input parameters and expected values.  One option is to place test parameters and expected results in individual or structured files in the test project.  Such an approach provides a significant improvement in test case organization; however, creating and editing the files can be a daunting task, especially if multiple test cases are included in a single file.  

Another option is to put test parameters and expected results in a database in a format that is easily queried.  This is the approach taken by the current library.  The EDennis.NetCoreTestingUtilities library only addresses _retrieval_ of test records during unit/integration testing.  For creation of test records, one additional library is needed:

* EDennis.MigrationsExtensions -- which creates a TestJson table and stored procedures for inserting and viewing test records

# TestJsonAttribute Class

The TestJsonAttribute class provides developers with the ability to obtain test input parameters and expected results from a database.  The class works with XUnit and SQL Server.

The TestJsonAttribute class and its supporting classes do several things behind the scenes, including:

* Retrieving and caching one or more set of test records from a TestJson table
* Building a parameterized query from the TestJsonAttribute parameters supplied to a test method 
* Retrieving all records (input parameters and expected result) for a particular test case
* Supplying typed input parameters and expected results as structured data back to test methods
* Deserializing data from test records into typed objects, arrays, or primitive values
* Throwing informative exceptions when one or more test records are missing from the database

## Constructor

The TestJsonAttribute class extends Xunit's DataAttribute class, which provides developers with a way of supplying parameterized test cases to test methods.  The constructor for the TestJsonAttribute class takes a large number of parameters:

### Constructor Parameters

| Name | Description|
| --- | --- |
| `string databaseName` | The name of the database (often the same as the application's database) |
| `string projectName` | The name of the project under test |
| `string className` | The name of the class under test |
| `string methodName` | The name of the method under test |
| `string testScenario` | A top-level category or significant variation of the test |
| `string testCase` | A label for the repetition of a test with different input parameters |
| `string serverName` | the name of the database server (default: (LocalDb)\MSSQLLocalDb) |
| `string testJsonSchema` | the name of test schema (default: _) |
| `string testJsonTable` | the name of test table (default: TestJson) |

## Extending TestJsonAttribute To Reduce Constructor Arity

TestJsonAttribute requires a large number of constructor arguments, most of which will have the same value for test methods in the same test class.  For this reason, it is often helpful to create one or more subclasses of TestJsonAttribute where most of the constructor arguments are hard-coded.  In essence, this is [partial application](https://en.wikipedia.org/wiki/Partial_application) applied to a constructor.  

As a strategy, the developer could embed within a test class an internal subclass of TestJsonAttribute where all but the methodName, testScenario, and testCase arguments are hard-coded.

### Example

```C#
public class SomeTestClass {
//...
    internal class TestJsonA : TestJsonAttribute {
        public TestJsonA(string methodName, string testScenario, string testCase) 
            : base("ColorDb", "EDennis.Samples.ColorDb", "ColorRepo", 
                  methodName, testScenario, testCase, \* defaults for other params *\) {
        }
    }
   //... test methods to follow
}
```

## Xunit Test Method Setup 

Each Xunit test method will have a '[Theory]` attribute and one or more attributes with `[TestJson]` or whatever subclass has extended TestJsonAttribute (e.g., `[TestJsonA]`).  

(to be continued)

(to be continued)