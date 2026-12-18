# MedMobile

A telemedicine platform that connects patients with doctors from government and private hospitals: find a hospital
or a doctor by specialty, book an online appointment and have the consultation over video.

> "Everyone has the right to health protection and qualified medical care."
> Constitution of the Republic of Uzbekistan, Article 48

Built in 2023 by the **DevZilla** team. This is a prototype: it is not maintained and not ready for production (see
[Project status](#project-status)).

## The problem

- **Distance.** Patients outside the city travel far to see a doctor.
- **Queues.** A visit to a clinic means waiting in line.
- **Lack of qualified doctors** in many districts.

MedMobile puts hospitals, doctors and patients on one platform so a patient can reach the right specialist online.

## Features

- **CRM for hospitals.** Hospitals, their admins and doctors in one system, with roles: super admin, hospital admin,
  doctor, patient.
- **Patient registration and login.** JWT authentication on top of ASP.NET Core Identity.
- **Hospital and doctor search.** Doctors filtered by specialty and by hospital.
- **Doctor schedule.** Doctors publish time slots on a calendar, each with an optional meeting link.
- **Online appointments.** A patient books a slot; a booking is waiting, cancelled (with a reason) or completed.
- **Video consultations** in the browser through [Jitsi Meet](https://jitsi.org/).
- **Call notifications.** A SignalR hub (`/hubs/messenger`) tells the patient that the doctor is calling.

## Screenshots

| Patient registration | Doctor's calendar |
|---|---|
| ![Registration](docs/screenshots/registration.jpg) | ![Calendar](docs/screenshots/doctor-calendar.jpg) |

## Who it is for

- Government hospitals and clinics
- Private hospitals and clinics
- Doctors
- Patients who want medical care without travelling or queueing

## Architecture

```mermaid
flowchart LR
    subgraph Hospitals
        A[Hospital admin]
        D[Doctor]
    end
    P[Patient]

    A & D --> W[React web apps]
    P --> W
    W -- REST + JWT --> API[MedMobile.Api<br/>ASP.NET Core 7]
    W -. SignalR .-> API
    API --> DB[(SQL Server)]
    W -- video --> J[Jitsi Meet]
```

One central API serves every hospital, doctor and patient.

| Part | Stack |
|---|---|
| API | ASP.NET Core 7, EF Core 7 + SQL Server, ASP.NET Core Identity, JWT bearer auth, SignalR (MessagePack), Swagger |
| Web | React 18, Vite 3, Redux Toolkit, Bootstrap 5 + Sass, FullCalendar, i18next (uz, ru, en), `@jitsi/react-sdk` |
| CI | GitHub Actions workflow generated in C# with [ADotNet](https://github.com/hassanhabib/ADotNet) |

The API is layered in the style of [The Standard](https://github.com/hassanhabib/The-Standard): controllers →
services → brokers (storage, logging, user and role management).

## Repository layout

```text
MedMobile.Api/                       ASP.NET Core API
  Brokers/                           storage (EF Core DbContext), logging, Identity user and role managers
  Controllers/                       REST endpoints, routes are api/[controller]/[action]
  Hubs/                              SignalR MessengerHub
  Migrations/                        EF Core migrations
  Data/SeedData.cs                   demo roles, users, hospitals, specialties and doctors
MedMobile.Api.Infrastructure.Build/  generates .github/workflows/dotnet.yml
MedMobile.Web/client/                web app for patients and doctors (registration, booking, calendar, video)
MedMobile.Web/admin/                 admin dashboard (hospitals)
package.json                         shared web dependencies: Jitsi and SignalR clients
docs/screenshots/                    screenshots for this README
```

## Domain model

| Entity | Meaning |
|---|---|
| `User`, `Role` | Identity users with the roles `SuperAdmin`, `Admin` (hospital admin), `Doctor`, `Patient` |
| `Hospital` | A clinic with its admin user |
| `Doctor` | A doctor user who works at a hospital |
| `Field`, `DoctorField` | Medical specialties and the doctors who practise them |
| `TimeLine` | A doctor's time slot: title, start, end, optional meeting URL |
| `Session` | A patient's booking of a slot: `Waiting`, `Canceled` (with a reason) or `Completed` |
| `File` | An uploaded file, stored in the database |

## API

Swagger UI is at `/swagger` in Development. Log in with `POST /api/Identity/Login`, then send
`Authorization: Bearer <token>`.

| Controller | Endpoints |
|---|---|
| `Identity` | `POST Login` |
| `Users` | `POST RegisterPatient`, `POST AddDoctor` |
| `Hospitals` | `POST AddHospital`, `GET GetAllHospitals`, `GET GetHospitalById` |
| `Doctors` | `GET GetAllDoctors` (filter by `fieldIds`, `hospitalId`), `GET GetDoctorById` |
| `Fields` | `GET GetFields` (search, paging) |
| `TimeLine` | `POST AddTimeLine`, `GET GetDoctorTimeLines`, `GET RemoveTimeLineById` |
| `Session` | `POST AddSession`, `POST CancelSession`, `GET GetSessionById`, `GET GetAllSessions` |
| `Files` | `POST AddFile`, `GET GetFile`, `DELETE DeleteFile` |

SignalR hub: `/hubs/messenger`. The server calls `OnSessionCall(userId)` and `OnAvailableSession(sessionId, userId)`
on clients.

## Getting started

### Prerequisites

- [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)
- SQL Server: LocalDB (comes with Visual Studio on Windows) or any SQL Server instance
- Node.js 16 or 18 and Yarn. The web apps were built in 2023 on Vite 3; newer Node versions are untested.

### API

1. Use your own JWT signing key instead of the one in `appsettings.json`:

   ```bash
   dotnet user-secrets init --project MedMobile.Api
   dotnet user-secrets set "JWT:Secret" "$(openssl rand -base64 32)" --project MedMobile.Api
   ```

2. Optional: point `ConnectionStrings:DefaultConnection` to your SQL Server. The default is
   `(localdb)\mssqllocaldb`, database `MedMobile`.

3. Run it:

   ```bash
   dotnet run --project MedMobile.Api
   ```

   The API listens on http://localhost:5000 and https://localhost:5001; Swagger is at https://localhost:5001/swagger.
   Migrations are applied and demo data is seeded on start.

### Demo accounts

The seed creates these users, all with the password `@Admin123`. They are for local development only.

| Role | Email |
|---|---|
| Super admin | `superadmin@gmail.com` |
| Hospital admin | `govadmin@gmail.com`, `privateadmin@gmail.com` |
| Doctor | `allergist@gov.uz`, `cardiologist@gmail.com` |
| Patient | `youngpateint@gmail.com`, `oldpateint@gmail.com` |

It also adds two hospitals (government and private) and three specialties (allergist, anesthesiologist,
cardiologist).

### Web apps

The Jitsi and SignalR client packages are declared in the root `package.json`, so install them first:

```bash
yarn install
```

Then, in `MedMobile.Web/client/.env` (and `MedMobile.Web/admin/.env`), point the apps to your API:

```env
VITE_APP_API_URL=https://localhost:5001/api
```

Run the client app:

```bash
cd MedMobile.Web/client
yarn install
yarn dev
```

It opens on http://localhost:3000. The admin app is set up the same way in `MedMobile.Web/admin`. Both use port
3000, so start the second one with `yarn dev --port 3001`.

## Project status

MedMobile is a 2023 prototype and is no longer developed. Before using any of it for real patients:

- The controllers have no `[Authorize]` attributes: every endpoint is open, even without a token.
- The JWT key in `appsettings.json` is public: always set your own (see above).
- The web app's SignalR connection still points to a placeholder URL, so call notifications do not reach the browser.
- The Hangfire packages are referenced but not used.
- There are no automated tests.

## Team

**DevZilla**

| Name | Role | GitHub |
|---|---|---|
| Sokhib Jaynarov | Backend (C#, .NET) | [@sokhibjaynarov](https://github.com/sokhibjaynarov) |
| Nafisa O'taboyeva | Backend (C#, .NET) | [@NafisaUtaboyeva](https://github.com/NafisaUtaboyeva) |
| Shakhzod Namazbaev | Frontend (ReactJS) | [@namazbaev](https://github.com/namazbaev) |
| Ozodbek Xayrullayev | Frontend (ReactJS) | [@OzodbekX](https://github.com/OzodbekX) |
| Abdulaziz Mardonov | UI/UX design | |

## License

[MIT](LICENSE) © 2023 Sokhib Jaynarov
