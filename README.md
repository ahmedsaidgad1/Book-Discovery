# Book Discovery

A bilingual full-stack web application that helps readers discover books, explore a catalogue, rate and review titles, and organize a personal reading list. The interface supports Arabic and English, right-to-left (RTL) layout, and light/dark themes.

> **Project status:** Educational MVP. The application is intended for local development and demonstration. Production readiness is not claimed.

## Features

- User registration and sign-in using JWT authentication
- Browse, search, and view book details
- Filter books by genre through the API
- Rate books from 1 to 5 stars
- Write or update a review for a book
- Manage a personal reading list with three statuses: **Want to read**, **Reading**, and **Finished**
- View book recommendations
- Choose genre interests for filtering recommendations during the current frontend session
- Allow administrators to add books to the catalogue
- Switch between Arabic and English, including RTL layout
- Switch between light and dark themes
- Open external reading or preview links when provided for a book

### Current limitations

- Genre selections made through the current frontend are session-only and reset after a page refresh. Although the API includes endpoints for reader interests, the frontend does not currently persist those selections.
- Reader profiles, following, and community features are planned ideas, not implemented features in this MVP.
- Reading links may lead to a preview or search page; the application does not host or distribute copyrighted books.
- The database is initialized using `EnsureCreated()` and startup SQL. A complete, versioned EF Core migration workflow has not yet been established.

## Technology Stack

| Area | Technology |
| --- | --- |
| Backend | C#, .NET 8, ASP.NET Core Web API |
| ORM | Entity Framework Core 8 |
| Database | Microsoft SQL Server |
| Authentication | JWT Bearer Authentication |
| Frontend | React 18 |
| Frontend tooling | Vite 6 |
| API documentation | Swagger / OpenAPI |

## Project Structure

```text
Book-Discovery/
├── backend/
│   └── BookDiscovery.Api/
│       ├── Controllers/
│       ├── Data/
│       ├── Models/
│       ├── Services/
│       ├── Properties/
│       ├── Program.cs
│       ├── appsettings.json
│       └── BookDiscovery.Api.csproj
├── frontend/
│   ├── src/
│   │   ├── main.jsx
│   │   └── style.css
│   ├── index.html
│   └── package.json
├── docs/
│   └── PORTFOLIO_CHECKLIST.md
├── .gitignore
└── README.md
```

## Requirements

Install the following:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 20 or later](https://nodejs.org/)
- SQL Server Express, or another accessible SQL Server instance

The default database connection targets the local SQL Server Express instance `.\\SQLEXPRESS`.

## Getting Started

### 1. Clone the repository

```powershell
git clone https://github.com/ahmedsaidgad1/Book-Discovery.git
cd Book-Discovery
```

### 2. Configure the backend

The API requires a JWT signing key containing at least 32 UTF-8 bytes. Set a unique development key in PowerShell before starting the API:

```powershell
$env:Jwt__Key = "Replace-With-Your-Own-Unique-Development-Key-At-Least-32-Bytes"
```

Do not commit real secrets, tokens, or production credentials to Git.

The default SQL Server connection string is in `backend/BookDiscovery.Api/appsettings.json`. If your SQL Server instance is different, set `ConnectionStrings__DefaultConnection` to the appropriate connection string.

To configure the administrator account, set `Admin__Email` to the email address that should receive the Admin role in generated JWTs.

### 3. Run the backend

From the repository root:

```powershell
dotnet restore .\backend\BookDiscovery.Api\BookDiscovery.Api.csproj
dotnet run --project .\backend\BookDiscovery.Api\BookDiscovery.Api.csproj
```

The configured development URL is:

- API: [http://localhost:5080](http://localhost:5080)
- Swagger UI: [http://localhost:5080/swagger](http://localhost:5080/swagger)

Keep the backend terminal running.

### 4. Run the frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite development URL:

[http://localhost:5173](http://localhost:5173)

The frontend uses `http://localhost:5080` as its default API URL. To use another API address, define `VITE_API_URL` before starting the frontend.

## Configuration Reference

| Variable | Purpose |
| --- | --- |
| `Jwt__Key` | Required JWT signing key (minimum 32 UTF-8 bytes) |
| `Admin__Email` | Email address granted the Admin role in generated tokens |
| `ConnectionStrings__DefaultConnection` | SQL Server connection string |
| `VITE_API_URL` | Backend API base URL used by the frontend |

Use environment variables or a secret manager for secrets and deployment-specific settings.

## Database Notes

On startup, the API uses EF Core's `EnsureCreated()` and additional SQL statements to prepare required tables/columns and initial book/genre data. This is a development-oriented setup, not a complete database migration strategy.

If you already have a local database containing data, back it up before making schema changes. Do not run migration commands against an existing database until its schema and migration baseline have been reviewed.

## Manual Smoke-Test Checklist

Before presenting a new release or demo, verify the following against the current version:

- [ ] Register a test account and sign in
- [ ] Browse the catalogue and search for a book or author
- [ ] Open a book and follow its reading/preview link
- [ ] Add a book to the reading list
- [ ] Change a reading-list status and remove a book
- [ ] Rate a book and confirm the displayed rating
- [ ] Write a review, edit it, and confirm it is not duplicated
- [ ] View recommendations and try genre filtering
- [ ] Switch between Arabic and English and verify RTL layout
- [ ] Switch between light and dark themes
- [ ] Verify that a non-admin account cannot add books
- [ ] Verify that the API refuses to start when the JWT key is missing or too short

## Documentation

See [docs/PORTFOLIO_CHECKLIST.md](docs/PORTFOLIO_CHECKLIST.md) for demo preparation, recommended screenshots, and portfolio guidance.

## Future Improvements

- Persist reader genre interests through the frontend
- Establish a safe, versioned EF Core migration workflow
- Add automated backend and frontend tests
- Add account recovery and email verification
- Improve moderation, privacy controls, and API rate limiting
- Add reader profiles and community features
- Prepare deployment-specific configuration and production hosting

## For Reviewers

Book Discovery is a full-stack educational project demonstrating a React frontend integrated with an ASP.NET Core Web API and SQL Server. It includes authentication, book catalogue workflows, ratings, reviews, reading lists, recommendations, and bilingual UI support.

The setup instructions and smoke-test checklist are provided to help reviewers run and evaluate the current MVP.
