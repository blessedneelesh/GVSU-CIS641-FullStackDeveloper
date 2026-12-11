# Backend Tests

The backend uses **xUnit** tests targeting **.NET 10**. Tests are organized into two projects:

- `AutoPlex.Module.Tests` tests controllers, services, and selected application integrations.
- `AutoPlex.Repository.Tests` tests repository and data-access behavior.

Both projects load test configuration from `appsettings.test.json`. The module tests also start the application with `WebApplicationFactory` and use an `HttpClient` for application-level requests.

### Run the tests

Run these commands from `src/ServicePeer/AutoPlex`:

```powershell
dotnet test AutoPlex.slnx
```

To run one test project, use:

```powershell
dotnet test AutoPlex.Module.Tests/AutoPlex.Module.Tests.csproj
dotnet test AutoPlex.Repository.Tests/AutoPlex.Repository.Tests.csproj
```

Tests can also be run and filtered from Visual Studio Test Explorer by selecting **Test > Test Explorer**, then choosing **Run All** or a specific test.

# Frontend Tests

Frontend tests use **Vitest** with **jsdom** and **Testing Library**.

- UI and component tests simulate user actions and verify rendered pages, dialogs, filters, pagination, and state changes.
- Redux tests validate actions, reducers, sagas, and selectors.
- Service tests cover API-related behavior, including mappers and error handling.
- Tests are located in `src/FeaturePeer/autoplex/src/__tests__`. Vitest's jsdom environment is configured in `src/FeaturePeer/autoplex/vite.config.ts`.

Run the commands below from `src/FeaturePeer/autoplex`:

```bash
npm test          # watch mode
npm run test:run  # one-time run
npm run test:coverage
```

The scripts are defined in `src/FeaturePeer/autoplex/package.json`.
