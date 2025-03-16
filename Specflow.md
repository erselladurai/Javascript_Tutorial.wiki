



<html><head></head><body><h3>Summary</h3>

Method | Command | Purpose
-- | -- | --
Run a specific test method | dotnet test --filter "FullyQualifiedName=Namespace.ClassName.MethodName" | Run a single test
Run all tests in a class | dotnet test --filter "FullyQualifiedName=Namespace.ClassName" | Run all tests in a class
Run tests by category | dotnet test --filter "Category=Addition" | Run tests with a specific [Trait]
Run test by name | dotnet test --filter "TestCaseFilter=AddNumbersTest" | Run a test with a specific name
Skip tests | [Fact(Skip = "Skipping reason")] | Skip tests manually
Run tests in Visual Studio | Test Explorer | Run or filter tests

</body></html>

<html><head></head><body><h3>Summary</h3>

Method | Command | Purpose
-- | -- | --
Run a specific test method | dotnet test --filter "FullyQualifiedName=Namespace.ClassName.MethodName" | Run a single test
Run all tests in a class | dotnet test --filter "FullyQualifiedName=Namespace.ClassName" | Run all tests in a class
Run tests by category | dotnet test --filter "Category=Addition" | Run tests with a specific [Trait]
Run test by name | dotnet test --filter "TestCaseFilter=AddNumbersTest" | Run a test with a specific name
Skip tests | [Fact(Skip = "Skipping reason")] | Skip tests manually
Run tests in Visual Studio | Test Explorer | Run or filter tests
Run a specific scenario | dotnet test --filter "FullyQualifiedName=Namespace.Feature.Scenario" | Run one test
Run tests by tag | dotnet test --filter "TestCategory=smoke" | Run tests with @smoke tag
Run a specific feature | dotnet test --filter "FullyQualifiedName=Namespace.Feature" | Run all scenarios in a feature
Run from Visual Studio | Test Explorer | Run or filter tests
Run in CI/CD | dotnet test --filter "TestCategory=regression" | Run tagged tests in pipelines

</body></html>