# NetCoreTestingUtilities Wiki
The NetCoreTestingUtilities package provides supplementary tools for .NET Core 2 unit testing.  The package is divided into three main classes:
1. **ObjectExtensions** -- which provides methods for loading objects from JSON and SQL, generating JSON from objects, and performing deep comparisons of objects.
2. **Json** -- which provides methods similar to ObjectExtensions, but which targets a JSON.NET JToken, rather than objects of specific classes.
3. **JsonAssert** -- which provides a highly structured, file-driven testing framework, in which test cases are specified in JSON files.

