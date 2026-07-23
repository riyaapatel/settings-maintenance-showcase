# Settings.Maintenance 

> An open-source .NET NuGet package that automates the setup of common Settings and Maintenance modules by generating the required database objects and providing reusable C# APIs.

**NuGet Package:** https://www.nuget.org/packages/Settings-Maintenance

---

## About

While working across multiple .NET applications, I noticed that nearly every project required the same **Settings** and **Maintenance** functionality. Each new application involved creating identical database tables, stored procedures, C# models, repositories, and service logic before any business features could be developed.

Instead of repeating this work for every project, I built **Settings.Maintenance** to automate the entire process.

The package validates the target database during application startup, creates any missing tables and stored procedures, and exposes reusable .NET classes for interacting with the generated modules. This significantly reduced repetitive setup work and allowed new projects to start with a standardized implementation.

The package was adopted across **10+ production .NET applications**, helping standardize code patterns and eliminate boilerplate throughout the team.

> **Note:** The source code was developed as part of my professional work and cannot be made public. This repository serves as documentation for the published NuGet package.

---

## What It Does

After installation, the package automatically:

- Verifies that the required database objects exist
- Creates missing tables
- Creates required stored procedures
- Exposes reusable C# classes and methods
- Eliminates repetitive setup for Settings and Maintenance modules
- Ensures a consistent implementation across applications

Instead of manually building the same infrastructure for every project, developers can install the package and begin using the functionality immediately.

---

## Why I Built It

The motivation behind this package was simple: **stop solving the same problem repeatedly.**

Rather than copying the same database scripts and C# implementation into every project, I wanted a reusable solution that could bootstrap itself, reduce onboarding time, and encourage consistency across the codebase.

Beyond saving development time, it also reduced maintenance overhead by allowing improvements to be made in one place instead of across multiple applications.

---

## Technologies

- C#
- .NET
- SQL Server
- ADO.NET
- NuGet

---

## Impact

- Adopted across **10+ production applications**
- Automated creation of database tables and stored procedures
- Removed repetitive Settings and Maintenance boilerplate
- Reduced project setup time for new applications
- Encouraged consistent implementation and coding standards across the team

---

## Installation

Install directly from NuGet:

```bash
dotnet add package Settings-Maintenance
```

or using the NuGet Package Manager:

```powershell
Install-Package Settings-Maintenance
```

---

## Reflection

This project reinforced an engineering principle I strongly believe in: if a solution is being implemented repeatedly, it should be abstracted into a reusable tool.

Building **Settings.Maintenance** allowed me to solve a recurring problem once and enable every future project to benefit from it. Seeing it adopted across multiple production applications was especially rewarding because it demonstrated the practical value of investing in internal developer tooling.
