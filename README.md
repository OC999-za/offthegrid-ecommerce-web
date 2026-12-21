# OffTheGrid — E-Commerce Website (Frontend)

Youtube video presentation: [Presentation](https://youtu.be/rh1yDe9KVV8)

An ASP.NET Web Forms storefront for **OffTheGrid**, an online shop for off-grid living
products (solar, water purification, and home security). This repository is the
customer- and admin-facing website; it talks to a separate WCF service for all data
and business logic.

> **Group project.** Built by a team of four as a university project. See
> [Team & contributions](#team--contributions) below. This fork is maintained for
> portfolio purposes; the original team repository is linked as `upstream`.

## Features

- Browse products by category, search, and view product details
- Shopping cart and checkout
- User registration and login (passwords hashed before storage)
- Order history and invoices
- Admin area: add/edit products, manage orders, and a sales reporting dashboard

## Tech stack

- **ASP.NET Web Forms** (.NET Framework 4.7.2, C#)
- **WCF** service client (`ServiceReference1`) for all data access
- **SQL Server LocalDB** (via the service)
- Master pages, server controls, Roslyn (`Microsoft.CodeDom.Providers.DotNetCompilerPlatform`)

## Architecture

```
Browser ──> OffTheGrid Website (this repo, ASP.NET Web Forms)
                │  basicHttpBinding
                ▼
          OffTheGrid WCF Service ──> SQL Server LocalDB
          (separate repo: GroupProjectService)
```

## Running locally

You need **both** repositories, Visual Studio 2022 (or MSBuild + IIS Express), and
SQL Server LocalDB.

1. Clone this repo and the service repo side by side.
2. Set up the database and start the **service** first — see its README. It must be
   reachable at `http://localhost:55007`.
3. Open `OffTheGrit1.sln` in Visual Studio and press **F5** (or run with IIS Express on
   port `64473`).
4. Browse to `http://localhost:64473/homepage.aspx`.

Demo logins (created by the service's `Database-Setup.sql`):

| Role     | Email                  | Password   |
|----------|------------------------|------------|
| Customer | customer@example.com   | `00000000` |
| Admin    | admin@example.com      | `00000000` |

## Team & contributions

A four-person university group project, split into backend and frontend.

**Frontend — this repo (ASP.NET Web Forms):**
- Keitumetse Hlahane ([Keitumain](https://github.com/Keitumain))
- Bradley Mamogobo ([Bradley-mams](https://github.com/Bradley-mams))

**Backend — the [WCF service repo](https://github.com/keitu-lab/GroupProjectService):**
- Bradley Thutse
- Njabulo Zwane ([Inno2580](https://github.com/Inno2580))

> This repository is mirrored on my account for completeness of the full project.
> The frontend was built by Keitumetse and Bradley Mamogobo; my own work was the
> backend WCF service (linked above).

Original team repository: https://github.com/keitu-lab/GroupProject

## Notes / possible improvements

- Password hashing uses unsalted SHA-1; a modern app should use PBKDF2, bcrypt, or Argon2.
- No real customer data is included in this repository; the setup script seeds only
  sample products and two demo accounts.
