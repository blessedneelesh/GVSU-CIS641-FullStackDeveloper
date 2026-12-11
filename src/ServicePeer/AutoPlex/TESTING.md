# Testing

AutoPlex uses xUnit tests targeting .NET 10. Tests are organized into two projects:

- `AutoPlex.Module.Tests` tests controllers, services, and selected application integrations.
- `AutoPlex.Repository.Tests` tests repository and data-access behavior.

Both projects load their test configuration from `appsettings.test.json`. The module tests also start the application with `WebApplicationFactory` and use an `HttpClient` for application-level requests.

## Run the tests

From the solution directory, run all tests with:

```powershell
dotnet test AutoPlex.slnx
```

To run one test project, use:

```powershell
dotnet test AutoPlex.Module.Tests/AutoPlex.Module.Tests.csproj
dotnet test AutoPlex.Repository.Tests/AutoPlex.Repository.Tests.csproj
```

Tests can also be run and filtered from Visual Studio Test Explorer by selecting **Test > Test Explorer**, then choosing **Run All** or a specific test.
