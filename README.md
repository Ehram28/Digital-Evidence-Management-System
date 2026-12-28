<div align="center">

# 🧾 Digital Evidence Management System

**Case management · SHA-256 evidence integrity · Chain of custody · Audit trail**

[![.NET](https://img.shields.io/badge/.NET_8-ASP.NET_Core_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-0f1a12?style=for-the-badge&logo=csharp&logoColor=39d353)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-LocalDB-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![DFIR](https://img.shields.io/badge/DFIR-Evidence_Integrity-d4af37?style=for-the-badge&logo=shield&logoColor=white)](#)

`evidence > assumptions`

<img src="./preview-dashboard.png" alt="Digital Evidence Management System dashboard" width="100%"/>

</div>

---

## 🗂️ Overview

A role-based **ASP.NET Core MVC** application that models a digital-forensics lab workflow: cases are created, evidence files are uploaded and hashed, every hand-off is written to a **chain-of-custody** record, and every action lands in an **audit log**. Built as a portfolio-grade demonstration of secure authentication, role-based access control, evidence verification and clean MVC separation.

## ✨ Highlights

- 📊 **Case dashboard** — search, status filters, priorities and recent activity at a glance
- 🔐 **Evidence upload with SHA-256 hashing** — integrity can be re-verified at any time
- ⛓️ **Chain-of-custody history** — who touched which evidence, and when
- 🛡️ **Role-based access control** — four lab roles with least-privilege permissions
- 🧑‍⚖️ **Admin case controls** — edit, complete, cancel with a reason, remove empty cases
- 📜 **Audit logging** — sign-ins, case activity, uploads, downloads and hash verification
- 🔑 **Secure authentication** — cookie auth with PBKDF2-SHA256 password hashes

## 👥 Roles & Permissions

| Role | Can do |
|---|---|
| **Administrator** | Full case and evidence management, admin controls |
| **Investigator** (Examiner) | Create cases, upload evidence, verify hashes, download evidence |
| **Reviewer** | Review records and verify hashes only |
| **Reader** | Read-only dashboard, case and metadata access |

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| Framework | ASP.NET Core MVC on .NET 8 |
| Language | C# |
| Database | SQL Server / LocalDB (ADO.NET, `Microsoft.Data.SqlClient`) |
| Auth | Cookie authentication · PBKDF2-SHA256 password hashing |
| Frontend | Razor views · Bootstrap · custom CSS |
| Integrity | SHA-256 file hashing · chain-of-custody entries · audit log |

## 🏗️ Architecture

```
Controllers/   Account · Cases · Evidence · Home
Models/        CaseRecord · EvidenceItem · ChainOfCustodyEntry · AppUser · ViewModels/
Data/          CaseRepository · EvidenceRepository · AuditLogRepository · UserRepository
Services/      FileHashService · PasswordHashService · AuditLogService · CurrentUserService
Security/      AppRoles (role definitions & permission groups)
Sql/           01_create_schema.sql · 02_add_auth_seed_passwords.sql · 03_add_case_admin_workflow.sql
Views/         Razor views for Account, Cases, Evidence, Home
Docs/          PROJECT_REFERENCE.md — full technical reference
```

## 🚀 Quick Start

**Prerequisites:** .NET 8 SDK and SQL Server LocalDB.

1. Create the database:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -d master -Q "CREATE DATABASE DigitalEvidenceLab"
sqlcmd -S "(localdb)\MSSQLLocalDB" -d DigitalEvidenceLab -i Sql\01_create_schema.sql
```

2. Run the app:

```powershell
dotnet run
```

3. Open `http://localhost:5191` and sign in with the seeded demo account:

```text
LAB\admin / Admin123!
```

> ⚠️ The demo credentials above are seeded for local evaluation only. Change or remove seeded accounts before any real deployment.

## 📚 Documentation

The full technical reference — project structure, database notes, seeded accounts, authentication details, evidence hashing workflow and forensic integrity notes — lives in [Docs/PROJECT_REFERENCE.md](Docs/PROJECT_REFERENCE.md).

## 👤 Author

**Rizwan Ahmed** — BS Software Engineering, MUST · Digital forensics practitioner in training

[![GitHub](https://img.shields.io/badge/GitHub-Ehram28-0f1a12?style=flat-square&logo=github&logoColor=39d353)](https://github.com/Ehram28)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0ea5b7?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-rho-blue-12.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rizwan-ahmed-a42b9a295)
[![Email](https://img.shields.io/badge/Email-ehram0506%40gmail.com-e6edf3?style=flat-square&logo=gmail&logoColor=black)](mailto:ehram0506@gmail.com)

---

<div align="center">

*Chain of custody maintained. 🐠*

</div>
