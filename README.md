# NZ Walks API + Automated API Tests

An **ASP.NET Core Web API** for New Zealand walking regions, together with an **automated API test suite** written in C#.

## Tech stack

| Part | Tools |
|---|---|
| API | ASP.NET Core Web API (.NET 9), Entity Framework Core, SQL Server, AutoMapper, Swagger |
| Tests | NUnit, RestSharp, Reqnroll (BDD / Gherkin), Microsoft.Playwright |

## What the tests cover

- **Get all regions** and **get region by ID**
- **Create, update and delete** regions (full CRUD flow)
- **Data-driven tests** that run the same checks with different inputs
- **BDD scenarios** in plain English (`Features/*.feature`) alongside classic NUnit tests

## Project structure

```
NZWalks.API/            The Web API: controllers, DTOs, domain models, EF Core DbContext, migrations
NZWalks.API.Tests/
  ApiClients/           RestSharp client wrapping the Regions endpoints
  Builders/             Test data builders
  Configuration/        Test settings (base URL etc.)
  Features/             Gherkin scenarios (Reqnroll)
  StepDefinitions/      Step definitions for the scenarios
  Tests/                NUnit tests, including data-driven and integration tests
```

## How to run

You need the .NET 9 SDK and SQL Server (LocalDB or a local instance).

```bash
# 1. Start the API
cd NZWalks.API
dotnet ef database update
dotnet run

# 2. In a second terminal, run the tests
cd NZWalks.API.Tests
dotnet test
```

Settings for the tests are in `NZWalks.API.Tests/.env.example` and `test.runsettings`.

## Design notes

- **API client layer:** tests call a typed client instead of raw HTTP, so they stay short and readable.
- **Builder pattern:** test data is created through builders, which keeps tests independent.
- **Two styles:** BDD scenarios for behaviour, NUnit tests for detailed and data-driven checks.
