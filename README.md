# FullStackDeveloper

**AutoPlex Motors** is the term project for CIS641 Software Analysis and Design. It is a software system that helps a vehicle dealership manage its day-to-day business. It tracks the vehicles a dealership buys from vendors, the customers it sells to, customer receivables, and the bank accounts through which money moves.

The current scope contains 18 incremental user stories in five phases. Each story can be built, tested, and merged on its own and depends only on earlier stories. Banking is built before receivables, so every customer payment is saved directly as a Bank Receipt. No temporary payment table is needed.

## Team Members and Roles

* [Neelesh Maharjan](https://github.com/blessedneelesh/CIS641-HW2-Maharjan) (Database Developer, Backend Developer, Frontend Developer)

## Prerequisites

- [PostgreSQL](https://www.postgresql.org/download/) and pgAdmin
- [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **ASP.NET and web development** workload
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js LTS](https://nodejs.org/) with npm
- [Git for Windows](https://git-scm.com/download/win), including Git Bash

## Run Instructions

### 1. Clone the project

Open Git Bash, then clone the repository and enter the project directory:

```bash
git clone https://github.com/blessedneelesh/GVSU-CIS641-FullStackDeveloper.git
cd GVSU-CIS641-FullStackDeveloper
```

### 2. Create and initialize the PostgreSQL database

1. Open pgAdmin and connect to your PostgreSQL server.
2. Create a database named `AutoPlex`, or use a different name and update the `AutoPlexDatabase` connection string in `src/ServicePeer/AutoPlex/AutoPlex.PeerApplication/appsettings.json`.
3. Open the [DDL script](https://github.com/blessedneelesh/AutoPlexMotors.github.io/blob/main/docs/AutoPlex_motors_DDL.sql) in pgAdmin's Query Tool and execute it against `AutoPlex` to create the database tables.
4. Open the [DML script](https://github.com/blessedneelesh/AutoPlexMotors.github.io/blob/main/docs/AutoPlex_motors_DML.sql) in the Query Tool and execute it after the DDL script to insert the seed data.

The default connection string is:

```text
Host=localhost;Port=5432;Database=AutoPlex;Username=postgres;Password=admin
```

Update the host, port, username, password, or database name if they differ from your PostgreSQL installation.

### 3. Start the .NET API

1. Open `src/ServicePeer/AutoPlex/AutoPlex.slnx` in Visual Studio.
2. Set `AutoPlex.PeerApplication` as the startup project.
3. Confirm that `appsettings.json` contains the correct PostgreSQL connection string.
4. Select the `https` or `http` launch profile. The existing profiles use:
   - HTTPS: `https://localhost:7003`
   - HTTP: `http://localhost:5182`
5. Click **Run** or press `F5`.
6. Open `/swagger` or `/openapi/v1.json` at the URL shown in the launch console.

If HTTPS certificate prompts or trust errors appear, run:

```bash
dotnet dev-certs https --trust
```

Use Swagger to test an API endpoint. A `200` response with an empty list means the API is running but seed data may not have been loaded.

### 4. Start the React app

Open Git Bash in `src/FeaturePeer/autoplex`:

```bash
cd "src/FeaturePeer/autoplex"
npm install
npm run dev
```

Vite starts the frontend at `http://localhost:5173` by default. Open that URL in a browser.

The Vite development server proxies API requests to `https://localhost:7003`, so keep the .NET API running while using the frontend.

### Troubleshooting

- **API connection fails:** Verify PostgreSQL is running and that the database name and credentials in `appsettings.json` are correct.
- **React cannot reach the API:** Verify the API is running on HTTPS port `7003` or update the proxy targets in `vite.config.ts`.
- **Database tables do not exist:** Execute the [DDL script](https://github.com/blessedneelesh/AutoPlexMotors.github.io/blob/main/docs/AutoPlex_motors_DDL.sql) against the database specified by the API connection string.
- **Seed data is empty:** Run the [DML script](https://github.com/blessedneelesh/AutoPlexMotors.github.io/blob/main/docs/AutoPlex_motors_DML.sql) after the DDL script.
- **`npm` is not recognized:** Reopen Git Bash after installing Node.js or confirm that Node.js is added to `PATH`.
- **CORS or certificate errors:** Confirm the frontend origin is allowed in `appsettings.Development.json` and trust the local HTTPS certificate.
