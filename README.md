# Student Admin Portal

A full-stack CRUD application for managing student records, built with an **ASP.NET Core Web API** back end and an **Angular** front end. The user interface is in Turkish.

![Student list with sorting and pagination](src/assets/gitI/sp2.png)

## Features

- Student list with search, column sorting and pagination
- Create, update and delete student records, including address and gender
- Profile photo upload
- Toast notifications for the result of each operation
- API documentation through Swagger UI

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Front end | Angular 16, Angular Material, RxJS, TypeScript |
| Back end | ASP.NET Core (.NET 6), Entity Framework Core 7, AutoMapper, Swashbuckle |
| Database | Microsoft SQL Server |

## Architecture

- **Repository pattern** (`IStudentRepository`, `IImageRepository`) keeps data access and file storage out of the controllers.
- **Separate data and domain models**, mapped with AutoMapper profiles.
- **EF Core migrations** define the database schema.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Students` | List all students |
| GET | `/Students/{studentId}` | Get one student |
| POST | `/Students/Add` | Create a student |
| PUT | `/Students/{studentId}` | Update a student |
| DELETE | `/Students/{studentId}` | Delete a student |
| POST | `/Students/{studentId}/upload-image` | Upload a profile photo |
| GET | `/Genders` | List gender options |

## Screenshots

| Swagger UI | Edit student |
| --- | --- |
| ![Swagger UI](src/assets/gitI/sa.png) | ![Edit student form](src/assets/gitI/sp4.png) |

## Getting Started

### Prerequisites

- .NET 6 SDK
- SQL Server (SQL Server Express works)
- Node.js and npm

### Back end

1. Check the `StudentAdminPortalDb` connection string in `Student.API/Student.API/appsettings.json`.
2. Create the database and run the API:

```bash
cd Student.API/Student.API
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

### Front end

```bash
npm install
npm start
```

Open `http://localhost:4200`. The front end expects the API at `https://localhost:44359` (the IIS Express profile). If your API runs on another address, update `baseApiUrl` in the service files under `src/app/students/`.
