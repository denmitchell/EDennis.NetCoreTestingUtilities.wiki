This class provides a Folder attribute for Xunit tests.  This attribute returns an enumeration of all files in the target folder.  The Folder attribute takes an optional path parameter and an optional extension parameter.  If the path parameter is not provided, the Folder attribute tries to compose the path using reflection -- where the test class name (with/without the word "Test(s)" in it) is used as a top-level folder and test method name (with/without the word "Test(s)" in it) is used as the second-level folder.  Example:

```C#
[Fact]
public void TestFromObject() {
    [Theory]
        [Folder("PersonRepo\\GetPersonById", "json")]
        public void GetPersonById(string file) {
            JsonAssert.ExecuteTest(new PersonRepo(), file);
        }
}
```
