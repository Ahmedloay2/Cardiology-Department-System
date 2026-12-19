# Cardiology Department System

**Cardiology WTever is a role-based hospital information system for managing patients, doctors, appointments, reports, and secure doctor-patient communication.**

The system provides digital workflows for a cardiology department: patients can register and maintain health and insurance information, doctors can manage appointments and create medical reports, and administrators can manage department users. The ASP.NET Core API uses JWT authentication and Entity Framework Core with PostgreSQL, while the static frontend is implemented with HTML, CSS, Bootstrap, and JavaScript.

## System Architecture

```mermaid
flowchart LR
    Browser["Web browser"]
    Frontend["Static frontend<br/>HTML, CSS, Bootstrap, JavaScript<br/>Frontend/"]
    Api["ASP.NET Core API<br/>.NET 9 / Swagger<br/>localhost:5011 or 7028"]
    Auth["JWT token service<br/>BCrypt password hashing"]
    Ef["Entity Framework Core"]
    Db[("PostgreSQL<br/>Neon/Postgres connection")]
    Uploads[("Local image storage<br/>wwwroot/uploads")]
    Swagger["Swagger UI<br/>API documentation"]
    HostedApi["Hosted API<br/>cardiology-department-system.runasp.net"]
    HostedFrontend["Hosted frontend<br/>cardio-w-tever.vercel.app"]

    Browser --> Frontend
    Frontend -->|"JSON / multipart requests"| Api
    Frontend -->|"Currently hard-coded hosted URL"| HostedApi
    Browser --> HostedFrontend
    Api --> Auth
    Api --> Ef
    Ef --> Db
    Api --> Uploads
    Api --> Swagger
```

### Repository Structure

| Path | Responsibility |
|---|---|
| [`BackEnd/Caridology-Department-System/`](BackEnd/Caridology-Department-System/) | .NET solution and backend project |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Program.cs`](BackEnd/Caridology-Department-System/Caridology-Department-System/Program.cs) | Application entrypoint, dependency injection, JWT, CORS, Swagger, middleware, and database setup |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Controllers/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Controllers/) | REST controllers for admins, doctors, patients, appointments, messages, and reports |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Services/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Services/) | Business logic, JWT generation, BCrypt hashing, status handling, image storage, and report operations |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Models/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Models/) | EF Core entities and `DBContext` |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Requests/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Requests/) | API request and profile DTOs with validation metadata |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/AutoMappers/`](BackEnd/Caridology-Department-System/Caridology-Department-System/AutoMappers/) | Entity and request/response mapping profiles |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Migrations/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Migrations/) | PostgreSQL Entity Framework migrations |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/Repository/`](BackEnd/Caridology-Department-System/Caridology-Department-System/Repository/) | Report repository abstraction |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/ValdiationAttributes/`](BackEnd/Caridology-Department-System/Caridology-Department-System/ValdiationAttributes/) | Custom appointment, Egyptian phone, and image-extension validation |
| [`BackEnd/Caridology-Department-System/Caridology-Department-System/wwwroot/`](BackEnd/Caridology-Department-System/Caridology-Department-System/wwwroot/) | Static file root and uploaded profile images under `uploads/` |
| [`Frontend/`](Frontend/) | Static web UI, JavaScript API integration, styles, and assets |
| [`documents/API.md`](documents/API.md) | Detailed endpoint documentation |
| [`schemas/`](schemas/) | ER and relational database diagrams |
| [`Caridology-Department-System.sln`](Caridology-Department-System.sln) | Root Visual Studio solution |

## Tech Stack

| Area | Technology |
|---|---|
| Backend | C#, ASP.NET Core 9, ASP.NET Core MVC, dependency injection |
| API & security | REST controllers, JWT bearer authentication, BCrypt.Net, role claims, CORS |
| Data | Entity Framework Core 9, Npgsql PostgreSQL provider, EF migrations |
| Mapping & validation | AutoMapper, DataAnnotations, custom validation attributes |
| API documentation | Swagger/OpenAPI through Swashbuckle, JWT bearer support |
| Frontend | HTML5, CSS3, Bootstrap, jQuery, vanilla JavaScript |
| Storage | PostgreSQL plus local `wwwroot/uploads` image storage |
| Development | Visual Studio / `dotnet` CLI, `dotnet ef` 9.0.4 |

## Core Features & Modules

### Identity and role management

- Separate registration/login flows for patients, doctors, and admins.
- BCrypt password hashing with an EF Core work factor of 12.
- JWT claims include user ID, email, first name, surname, role, and token ID.
- Role lookup is backed by seeded `Admin`, `Doctor`, and `Patient` roles.
- Account operations support profile retrieval, updates, soft deletion, and listing/searching.

### Patient health profiles

- Personal, family, emergency-contact, insurance, and medical-history fields.
- Optional blood type, allergies, chronic conditions, previous surgeries, and current medications.
- Egyptian mobile phone validation and `.jpg`, `.jpeg`, or `.png` profile images.
- Profile image uploads are saved below `wwwroot/uploads` and returned as Base64 image data.

### Doctor profiles

- Position, experience, salary, gender, address, contact information, and profile image.
- Searchable/paginated doctor profile lists and account management.

### Appointments

- Patients book confirmed appointments with an existing doctor.
- Future appointments are allowed up to seven days ahead, excluding today.
- Valid slots run from 16:00 through 21:30 in 30-minute increments.
- Rescheduling uses a database transaction: the original appointment becomes postponed and a new confirmed appointment is created.
- Patients may cancel their own appointments; assigned doctors may mark appointments as completed or missed.

### Medical reports

- Doctors create prescriptions/reports for completed appointments.
- Reports require a prescription of at least 10 characters.
- A report repository excludes reports marked as deleted.
- Reports are retrieved by appointment ID for authenticated users.

### Doctor-patient messaging

- Messaging is scoped through JWT patient/doctor identity claims.
- Send, retrieve, and soft-delete message operations.
- The delete operation marks a message as deleted and restricts deletion to an administrator or original sender according to service logic.

## API and Access Overview

- **Base URL:** `/api`
- **Swagger UI:** root URL (`https://localhost:7028/` or `http://localhost:5011/`)
- **Swagger JSON:** `/swagger/v1/swagger.json`
- **Authentication:** `Authorization: Bearer <jwt>`
- **Login:** `POST /api/{Patient|Doctor|Admin}/Login`
- **Request formats:** `application/json` for login and many operations; `multipart/form-data` for profile creation and updates
- **Upload limit:** 10 MB per multipart request
- **Success/error convention:** operation-specific DTO or entity responses; service failures commonly use `ResponseWrapperDto` with `statusCode`, `success`, `message`, and `errors`

### Representative endpoints

| Area | Endpoint | Access |
|---|---|---|
| Patient | `POST /api/Patient/Register` | Registration |
| Patient | `GET/PUT /api/Patient/Profile|UpdateProfile` | Patient/Admin profile logic |
| Doctor | `POST /api/Doctor/CreateDoctor` | Doctor creation |
| Doctor | `GET/PUT /api/Doctor/Profile|UpdateProfile` | Doctor/Admin profile logic |
| Admin | `POST /api/Admin/Login` and `POST /api/Admin/CreateAdmin` | Admin |
| Appointments | `POST /api/Appointment/BookAppointment` | Patient |
| Appointments | `POST /api/Appointment/RescheduleAppointment` | Patient |
| Appointments | `POST /api/Appointment/CancelAppointment` | Patient |
| Appointments | `POST /api/Appointment/MarkAppointment` | Doctor |
| Appointments | `GET /api/Appointment/GetAppointments` | Authenticated role context |
| Messages | `GET /api/Message/GetMessages`, `POST /api/Message/SendMessage`, `DELETE /api/Message/Delete` | Doctor/Patient/Admin logic |
| Reports | `POST /api/Report/CreateReport`, `POST /api/Report/UpdateReport` | Doctor |
| Reports | `GET /api/Report/GetReport` | Any authenticated user |

### Role summary

| Role | Scope |
|---|---|
| Admin | Manage admin, doctor, and patient accounts/profiles; view and delete records according to controller/service rules |
| Doctor | Manage doctor profile, view relevant schedules, mark appointments, create/update reports, and exchange messages |
| Patient | Register, manage own profile, book/cancel/reschedule appointments, and exchange messages |

## Getting Started

> **Docker status:** the repository does not currently contain a `Dockerfile`, `docker-compose.yml`, or Compose service configuration. The following guide uses the verified local .NET/PostgreSQL workflow.

### Prerequisites

- .NET SDK 9.0
- PostgreSQL 14 or newer, or a PostgreSQL-compatible hosted database
- PostgreSQL connection credentials
- Visual Studio 2022 or the .NET CLI
- A static-file server or VS Code Live Server for the HTML frontend

### Environment configuration

The repository has no `.env.example` file. Configure the ASP.NET Core settings in `appsettings.json`, `appsettings.Development.json`, or environment variables.

Create a local environment file for documentation/PowerShell use:

```powershell
New-Item -Path .env -ItemType File -Force
```

The equivalent settings are:

```dotenv
# PostgreSQL
ConnectionStrings__DefaultConnection=Host=localhost;Port=5432;Username=example_user;Password=example_password;Database=Cardiology_Department_DataBase

# JWT
Jwt__Key=change-me-with-at-least-32-random-characters
Jwt__Issuer=http://localhost:5011
Jwt__Audience=http://localhost:5011
Jwt__ExpiryInMinutes=120

# ASP.NET Core
ASPNETCORE_ENVIRONMENT=Development
ASPNETCORE_URLS=http://localhost:5011
ASPNETCORE_HTTPS_PORTS=7028
AllowedHosts=*
```

Never commit real database passwords or JWT signing keys. Replace the placeholder key with a long random value. The CORS policy already allows local frontend origins on ports `3000`, `3002`, `5501`, and `5502`.

### Database setup

Restore and apply migrations from the backend project:

```powershell
cd D:\projects\Cardiology-Department-System\BackEnd\Caridology-Department-System\Caridology-Department-System
dotnet tool restore
dotnet restore
dotnet ef database update
```

The migrations seed:

- Roles: `Admin`, `Doctor`, `Patient`
- Base statuses: `Active`, `Inactive`, `Deleted`, `Pending`

Appointment operations also require `Confirmed`, `Postponed`, `Cancelled`, `Completed`, and `Missed` status rows. Add them to the database when initializing a database that does not already contain these values.

### Build and launch

```powershell
cd D:\projects\Cardiology-Department-System\BackEnd\Caridology-Department-System\Caridology-Department-System
dotnet run --launch-profile http
```

The HTTP profile listens at `http://localhost:5011`; the HTTPS profile listens at `https://localhost:7028` and also exposes HTTP at `5011`.

For a static frontend server:

```powershell
cd D:\projects\Cardiology-Department-System\Frontend
# VS Code Live Server: open index.html and serve this folder
```

The frontend JavaScript currently contains a hard-coded hosted API URL. To use the local API, update the `API_BASE_URL` values in [`Login.js`](Frontend/assets/js/Login.js) and the `fetch` URLs in [`register.js`](Frontend/assets/js/register.js) and [`patientprofile.js`](Frontend/assets/js/patientprofile.js) to `http://localhost:5011/api`.

Useful checks:

```powershell
curl http://localhost:5011/swagger/v1/swagger.json
```

Open `http://localhost:5011/` for Swagger UI. Open `http://localhost:7028/` for the HTTPS launch profile.

### Exposed services and ports

| Service | Host port | Local URL |
|---|---:|---|
| ASP.NET HTTP API | 5011 | `http://localhost:5011` |
| ASP.NET HTTPS API | 7028 | `https://localhost:7028` |
| Swagger UI | 5011 / 7028 | `/` on the API host |
| Swagger JSON | 5011 / 7028 | `/swagger/v1/swagger.json` |
| Static frontend | selected by Live Server or local server | typically `http://127.0.0.1:5501` |
| PostgreSQL | 5432 | local PostgreSQL instance or configured hosted database |

## How to Use the System

### Initial login and bootstrap

The repository does not seed a default admin, doctor, or patient account and does not force an onboarding password-change flow. Bootstrap identities through the API:

1. Create an admin with `POST /api/Admin/CreateAdmin`.
2. Create a doctor with `POST /api/Doctor/CreateDoctor`.
3. Register a patient through `POST /api/Patient/Register` or the registration page.

Passwords must contain at least eight characters and include lowercase, uppercase, digit, and special-character characters.

### End-to-end workflow

1. Open `Frontend/index.html` or serve the [`Frontend/`](Frontend/) folder.
2. Open `login.html` and select the Patient, Doctor, or Admin role.
3. Submit the email and password. The API returns a `Token` and role-specific user object.
4. Keep the token in `Authorization: Bearer <token>` for protected operations.
5. For a patient:
   - Register at `register.html` with personal, contact, family, medical, insurance, and optional photo fields.
   - Open `patientprofile.html` to retrieve/update profile information.
   - Use `GET /api/Doctor/DoctorsList` to identify a doctor.
   - Call `POST /api/Appointment/BookAppointment` with a future valid slot and doctor ID.
   - Retrieve the day’s appointments with `GET /api/Appointment/GetAppointments?RequestedDate=...`.
   - Reschedule or cancel through the corresponding appointment endpoints.
6. For a doctor:
   - Login with a doctor account.
   - View assigned appointments.
   - Mark a scheduled appointment as completed or missed after its time.
   - Call `POST /api/Report/CreateReport` for a completed appointment.
7. For an administrator:
   - Login with an admin account.
   - Create and manage doctor/admin accounts or retrieve paginated user lists.
8. For communication:
   - Use `POST /api/Message/SendMessage?reciverID=<id>` with JSON text content.
   - Retrieve the conversation with `GET /api/Message/GetMessages?patientid=<id>&doctorid=<id>`.
   - Use `DELETE /api/Message/Delete?messageId=<id>` for authorized soft deletion.

## Documentation

- Detailed API examples: [`documents/API.md`](documents/API.md)
- Database diagrams: [`schemas/ER diagram.png`](schemas/ER%20diagram.png) and [`schemas/Relational.png`](schemas/Relational.png)
