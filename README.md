# DVLD - Driving & Vehicle License Department

DVLD is a desktop application for managing driving-license department operations. It provides a Windows Forms interface for handling people, users, applications, tests, licenses, drivers, renewals, replacements, and detained or international licenses.

This repository contains the **presentation layer** of a three-tier C# application. It depends on separate business and data-access projects.

## Features

- User login and password management
- People and driver records
- Local and international license applications
- Vision, written, and street test scheduling
- Test types and test appointments
- First-time, renewed, replaced, and detained license workflows
- Local and international license information
- Driver and license history
- Application types and fee management
- Role-based user administration

## Technology

- C#
- .NET Framework 4.7.2
- Windows Forms
- Visual Studio 2022
- SQL Server
- Three-tier architecture

## Project Structure

```text
DVLD/
├── Applications/       License and application workflows
├── Drivers/            Registered drivers
├── Licenses/           Local, international, and detained licenses
├── People/             Person records and controls
├── Tests/              Test types, appointments, and test-taking
├── User/               User management
├── Login/              Authentication
├── Global Classes/     Shared formatting, validation, and utilities
├── Resources/          Images and icons
├── frmMain.cs          Main application window
└── Program.cs          Application entry point
```

## Architecture

The solution is organized as:

- **DVLD**: Windows Forms presentation layer
- **DVLD_Business**: Business logic and entity classes
- **DVLD_DataAccess**: SQL Server access and database operations

The presentation layer references `DVLD_Business`, while `DVLD_Business` and `DVLD_DataAccess` form the supporting backend layers.

## Prerequisites

- Windows 10 or later
- Visual Studio 2022 with `.NET desktop development`
- .NET Framework 4.7.2 Developer Pack
- SQL Server or SQL Server Express
- The `DVLD_Business` and `DVLD_DataAccess` projects

## Getting Started

1. Clone this repository:

   ```bash
   git clone https://github.com/suadrajab10/DVLD.git
   cd DVLD
   ```

2. Place the related projects next to this repository:

   ```text
   parent-folder/
   ├── DVLD/
   ├── DVLD_Business/
   └── DVLD_DataAccess/
   ```

   This directory layout is required because `DVLD.sln` references `..\DVLD_Business` and `..\DVLD_DataAccess`.

3. Restore and configure the SQL Server database used by `DVLD_DataAccess`.

4. Update the database connection settings in `DVLD_DataAccess` to point to your SQL Server instance.

5. Open `DVLD.sln` in Visual Studio.

6. Build the solution and set `DVLD` as the startup project.

7. Run the application and sign in through `frmLogin`.

## Database

Configure the database connection in the **DVLD_DataAccess** project. The schema, stored procedures, and seed data must already exist in SQL Server or be restored separately.

No database backup or SQL setup script is included in this repository.

## Build

Open **DVLD.sln** in Visual Studio and build the solution:

- Debug: `Build > Build Solution`
- Release: `Build > Configuration Manager > Release`

The executable is generated in `bin\Debug` or `bin\Release`.

## Repository

- Repository: https://github.com/suadrajab10/DVLD
- Owner: [suadrajab10](https://github.com/suadrajab10)

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.
