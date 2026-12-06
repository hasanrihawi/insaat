# INSAAT

A **Windows desktop application** (WPF, C#, .NET Framework 4.5) for managing employees, their documents and employment contracts, with printable contract reports and an installer.

> Imported from Bitbucket with its full commit history (3 commits, 2022). A hard-coded password that was committed originally has been redacted.

## Solution layout (`INSAAT.sln`)

| Project | Description |
|---|---|
| `INSAAT.App` | WPF client using the MVVM pattern: login, employees, documents and contracts screens with add / edit dialogs. Contract report templates (`.mrt`) for fixed-term, indefinite and part-time contracts live in `Reports/`. |
| `INSAAT.DataAccess` | Entity Framework data access with separate contexts for contracts, documents and employees, plus migrations. |
| `INSAAT.Model` | Domain entities: `Employee`, `Contract`, `Document`. |
| `ReportingAPI.Designer` | Small WPF tool used to design the report templates. |
| `InsaatSetup` | Inno Setup installer project. |

## Tech stack

C#, WPF (MVVM, XAML styles and converters), Entity Framework with SQL Server, report templates, Inno Setup.

## Build

Open `INSAAT.sln` in Visual Studio, restore NuGet packages, configure the database connection string in `INSAAT.App/App.config` and build. The installer is built separately with Inno Setup from `InsaatSetup/`.
