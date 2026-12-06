# PetCare

PetCare is a microservices-based web application for pet care management, veterinary appointments and health records. The application connects pet owners and veterinarians and provides a central platform for managing pets, appointments, vaccinations, medications and medical history.

## Features

### Pet Owners

- User registration and authentication.
- Personal profile management.
- Adding, editing and deleting pets.
- Managing pet weight measurements.
- Visual representation of weight history.
- Viewing vaccinations and medications.
- Viewing complete pet health history.
- Searching for veterinarians.
- Viewing veterinarian availability.
- Booking, editing and cancelling appointments.
- Tracking appointment status.
- Viewing appointment notes.

### Veterinarians

- User authentication and profile management.
- Creating and managing a veterinarian profile.
- Managing available appointment slots.
- Viewing assigned appointments.
- Confirming, completing and cancelling appointments.
- Adding and deleting appointment notes.
- Viewing patient information.
- Automatic patient selection based on appointments.
- Managing vaccinations and medications.
- Viewing patient health history and weight measurements.

## Architecture

PetCare uses a microservices architecture. Each backend microservice is responsible for a specific business domain and has its own PostgreSQL database.

The React frontend communicates with the Frontend API, which forwards requests to the appropriate microservice.

```mermaid
flowchart TD
    U[Pet Owner / Veterinarian]
    F[React Frontend - Nginx]
    API[Frontend API - Express]

    U --> F
    F --> API

    API --> US[User Service]
    API --> PS[Pet Service]
    API --> VS[Veterinarian Service]
    API --> AS[Appointment Service]
    API --> HS[Health Service]

    US --> UDB[(User Database)]
    PS --> PDB[(Pet Database)]
    VS --> VDB[(Veterinarian Database)]
    AS --> ADB[(Appointment Database)]
    HS --> HDB[(Health Database)]

    PS -.-> US
    PS -.-> AS
    US -.-> AS
    VS -.-> US
    AS -.-> VS
    AS -.-> PS
    HS -.-> PS
```

## Microservices

| Service | Technology | Responsibility |
|---|---|---|
| User Service | Node.js, Express, Prisma | Authentication, authorization and user management |
| Pet Service | Node.js, Express, Prisma | Pet management and weight measurements |
| Veterinarian Service | ASP.NET Core, Entity Framework Core | Veterinarian profiles and availability |
| Appointment Service | ASP.NET Core, Entity Framework Core | Appointment booking, status management and notes |
| Health Service | Python, FastAPI, SQLAlchemy | Vaccinations, medications and health history |
| Frontend API | Node.js, Express, Axios | API gateway and request forwarding |
| Frontend | React, TypeScript, Vite, Nginx | User interface |

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- React Router
- Axios
- Lucide React
- Recharts
- CSS
- Nginx

### Backend

- Node.js
- Express.js
- Prisma ORM
- ASP.NET Core
- Entity Framework Core
- Python
- FastAPI
- SQLAlchemy
- Pydantic
- HTTPX

### Database and Infrastructure

- PostgreSQL
- Docker
- Docker Compose
- Docker networking
- Persistent Docker volumes
- REST APIs
- JSON Web Tokens (JWT)
- OpenAPI
- Git and GitHub

## Project Structure

```text
PetCare/
├── appointment-service/
├── veterinarian-service/
├── user-service/
├── pet-service/
├── health-service/
├── frontend-api/
├── frontend/
├── docs/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

Each application component contains its own implementation, dependencies and Dockerfile. The root `docker-compose.yml` builds and orchestrates all seven application components and their five PostgreSQL databases. The root `.env.example` provides the configuration template for Docker Compose.

## Docker Infrastructure

The complete application consists of 12 Docker containers managed by a single Docker Compose project named `petcare`. Each application image is built from the Dockerfile in its respective directory. Database containers use the official PostgreSQL Alpine images (version 16 for User and Pet, version 17 for Veterinarian, Appointment and Health).

| Container | Host Port |
|---|---:|
| petcare-frontend | 5173 |
| petcare-frontend-api | 8000 |
| petcare-user-service | 8001 |
| petcare-pet-service | 8002 |
| petcare-veterinarian-service | 8003 |
| petcare-appointment-service | 8004 |
| petcare-health-service | 8005 |
| petcare-user-db | 5433 |
| petcare-pet-db | 5434 |
| petcare-health-db | 5435 |
| petcare-veterinarian-db | 5436 |
| petcare-appointment-db | 5437 |

All backend services communicate through the shared Docker network named `petcare-network`.

Each database uses a separate service-specific network and a persistent Docker volume. The shared network and five database volumes are external resources, created once before the first startup. Compose creates the service-specific networks automatically. Database information is preserved when containers are stopped, restarted or recreated, provided the same volumes are reused.

The frontend uses a multi-stage Docker build. The React application is built using Node.js and served using Nginx.

Nginx also acts as a reverse proxy and forwards `/api` requests to the Frontend API.

## Getting Started

### Prerequisites

- Git
- Docker Desktop
- Docker Compose
- PowerShell

For local development without Docker:

- Node.js 24
- npm
- Python and .NET SDK versions compatible with the respective services

### 1. Clone the Repository

```bash
git clone https://github.com/matejadju/PetCare.git
cd PetCare
```

### 2. Configure Environment Variables

From the project root, create a local `.env` file using the provided template:

```powershell
Copy-Item .env.example .env
```

If `.env` already exists, keep it and update its values instead of overwriting it. Set the following variables:

| Variable | Purpose | Default / required value |
|---|---|---|
| `USER_DB_PASSWORD` | User database password | Required |
| `PET_DB_PASSWORD` | Pet database password | Required |
| `VET_DB_PASSWORD` | Veterinarian database password | Required |
| `APPOINTMENT_DB_PASSWORD` | Appointment database password | Required |
| `HEALTH_DB_PASSWORD` | Health database password | Required |
| `JWT_SECRET` | Shared HS256 signing and verification secret | Required |
| `JWT_ISSUER` | JWT issuer | `petcare-user-service` |
| `JWT_AUDIENCE` | JWT audience | `petcare-api` |
| `JWT_EXPIRES_IN` | Token lifetime | `1h` |
| `USER_DB_DATA_VOLUME` | User database volume name | `user-service_user_db_data` |
| `PET_DB_DATA_VOLUME` | Pet database volume name | `pet-service_pet_db_data` |

For a new installation, choose separate strong database passwords and a cryptographically random JWT secret of at least 32 bytes. Alphanumeric database passwords avoid escaping issues in the database connection strings. The central Compose configuration passes the shared JWT settings to the backend services and configures their internal service URLs.

When reusing existing database volumes, retain the original database passwords and volume names. Changing an environment variable does not change the password of an existing PostgreSQL user automatically.

Keep `.env` private and never commit passwords, tokens or other secrets. The `.env.example` file is a configuration template and should not contain actual secrets. Component-specific environment files may still be used for development outside Docker; they are not required for the central Docker Compose startup.

### 3. Initialize External Docker Resources

Make sure Docker Desktop is running. On a new installation, create the shared network and database volumes once:

```powershell
docker network create petcare-network

docker volume create user-service_user_db_data
docker volume create pet-service_pet_db_data
docker volume create petcare_veterinarian_data
docker volume create petcare_appointment_data
docker volume create petcare-health-data
```

If the network already exists, skip its creation. If custom values are configured for `USER_DB_DATA_VOLUME` or `PET_DB_DATA_VOLUME`, use those names instead of the corresponding defaults. Existing named volumes can be reused without recreating them.

Check the available resources with:

```powershell
docker network ls
docker volume ls
```

The shared network and the database volumes must exist before Compose starts because they are declared as external resources.

### 4. Start the Application

Run the following commands from the project root:

```powershell
docker compose config --quiet
docker compose up -d --build
```

Docker Compose builds the application images from their respective Dockerfiles, starts the databases and application containers, and applies the configured startup dependencies and healthchecks. User Service and Pet Service apply their existing Prisma database migrations during startup.

Check container status and logs:

```powershell
docker compose ps -a
docker compose logs -f
```

All 12 containers should be running. The 10 containers with configured healthchecks should become healthy; Veterinarian Service and Appointment Service do not currently define dedicated healthchecks. Press `Ctrl+C` to exit the log view without stopping the containers.

### 5. Access the Application

| Component | URL |
|---|---|
| React frontend | http://localhost:5173 |
| Frontend API | http://localhost:8000 |
| User Service Swagger UI | http://localhost:8001/docs/ |
| Pet Service Swagger UI | http://localhost:8002/docs/ |

The User and Pet services also expose their OpenAPI specifications at `/openapi.json` and `/openapi.yaml` on their respective ports.

### 6. Stop or Restart the Application

Stop all containers without removing them:

```powershell
docker compose stop
```

Start the existing containers again:

```powershell
docker compose up -d
```

Remove the containers and Compose-managed networks while retaining the external network and database volumes:

```powershell
docker compose down
```

Use `docker compose up -d --build` after changing application code or Dockerfiles. Do not remove the external database volumes unless permanent deletion of the stored data is intended.

## Local Development

The frontend and Frontend API can also run outside Docker while the backend microservices remain containerized.

From the project root, stop the Docker frontend and Frontend API containers before starting local development servers to avoid port conflicts:

```powershell
docker compose stop frontend frontend-api
```

Run the following development commands in separate terminals, starting from the project root. Create component-specific `.env` files from the corresponding templates if needed.

### Frontend API

```powershell
cd frontend-api
npm ci
npm run dev
```

The Frontend API runs on:

```text
http://localhost:8000
```

Example local configuration:

```dotenv
PORT=8000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
USER_SERVICE_URL=http://localhost:8001
PET_SERVICE_URL=http://localhost:8002
VETERINARIAN_SERVICE_URL=http://localhost:8003
APPOINTMENT_SERVICE_URL=http://localhost:8004
HEALTH_SERVICE_URL=http://localhost:8005
```

### React Frontend

```powershell
cd frontend
npm ci
npm run dev
```

Example local configuration:

```dotenv
VITE_API_URL=http://localhost:8000/api
```

The frontend runs on:

```text
http://localhost:5173
```

The Docker version uses the relative `/api` URL through the Nginx reverse proxy.

## API Overview

All frontend API requests use the `/api` prefix.

| Endpoint | Description |
|---|---|
| `/api/users` | User management |
| `/api/users/register` | User registration |
| `/api/users/login` | User authentication |
| `/api/users/me` | Current user information |
| `/api/pets` | Pet management |
| `/api/pets/{id}` | Individual pet information |
| `/api/pets/{id}/weights` | Pet weight measurements |
| `/api/veterinarians` | Veterinarian management |
| `/api/veterinarians/{id}/availability` | Veterinarian availability |
| `/api/appointments` | Appointment management |
| `/api/appointments/{id}/status` | Appointment status management |
| `/api/appointments/{id}/notes` | Appointment notes |
| `/api/vaccinations` | Vaccination records |
| `/api/medications` | Medication records |
| `/api/health-history/{petId}` | Pet health history |

Individual microservices are responsible for business logic, input validation, database operations and authorization.

The Frontend API forwards HTTP requests, authorization headers and responses between the frontend and backend microservices.

## Appointment Management

Pet owners can book appointments by selecting a pet, veterinarian and available appointment slot.

Appointments support four statuses:

- Pending
- Confirmed
- Completed
- Cancelled

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed
    Pending --> Cancelled
    Confirmed --> Completed
    Confirmed --> Cancelled
    Completed --> [*]
    Cancelled --> [*]
```

New appointments are created with the pending status.

Veterinarians can confirm or complete appointments. Pet owners can edit active appointments or cancel them. Editing an active appointment resets its status to pending.

The Appointment Service validates selected appointment slots and prevents duplicate active reservations for the same slot.

Appointment dates and times are displayed in the Europe/Ljubljana time zone.

## Health Records

The Health Service manages:

- Vaccination records.
- Medication records.
- Combined pet health history.

Pet owners can view health records for their own pets.

Veterinarians can create health records and update or delete records they created.

The Health Service communicates with the Pet Service to validate pet existence and access permissions.

## Authentication and Security

PetCare uses JWT-based authentication and role-based authorization.

Supported roles:

- OWNER
- VETERINARIAN

Implemented security mechanisms include:

- Password hashing.
- JWT validation.
- Protected frontend routes.
- Role-based endpoint authorization.
- Resource ownership validation.
- Input validation.
- Authorization header forwarding.
- Environment-based configuration.
- Separate databases for individual microservices.
- Database ports restricted to the local machine.

Authentication tokens are included in API requests using the Authorization header:

```text
Authorization: Bearer <token>
```

## Frontend Optimization

The React frontend uses route-based lazy loading with `React.lazy()` and `Suspense`.

Individual pages are loaded when required instead of loading the entire application during startup.

The weight history chart library is loaded as part of the Pet Details page.

During development, the main JavaScript bundle was reduced from approximately 796.83 kB in an earlier build to 332.14 kB after optimization.

This represents an approximately 58.3% reduction in the main bundle size.

## Testing

The following functionality was tested during development:

- User authentication and registration.
- User profile management.
- Pet CRUD operations.
- Weight measurement management.
- Vaccination and medication CRUD operations.
- Health history retrieval.
- Veterinarian profile management.
- Availability management.
- Appointment booking and status changes.
- Appointment notes.
- Role-based access restrictions.
- Resource ownership restrictions.
- Communication between microservices.
- Docker network connectivity.
- Nginx reverse proxy integration.
- Persistent database storage.
- Central Docker Compose startup and application functionality after migration from individual Compose files.

### Frontend Validation

```powershell
cd frontend
npm run build
npm run lint
npm audit
```

### Frontend API Dependency Validation

```powershell
cd frontend-api
npm audit
```

At the time of development testing, npm audit reported zero known vulnerabilities for both frontend projects.

### Docker Status

```powershell
docker compose config --quiet
docker compose config --services
docker compose ps -a
```

### Health Checks

```powershell
Invoke-RestMethod http://localhost:5173/health
Invoke-RestMethod http://localhost:8000/health
Invoke-RestMethod http://localhost:8001/health
Invoke-RestMethod http://localhost:8002/health
Invoke-RestMethod http://localhost:8005/
```

Docker healthchecks are configured for the databases, User Service, Pet Service, Health Service, Frontend API and frontend.

## Known Limitations and Future Improvements

- Restrict veterinarian access to patient records at the backend level based on assigned appointments.
- Prevent modification or deletion of availability slots associated with active appointments.
- Improve availability responses to identify already reserved slots.
- Add dedicated healthchecks to the Veterinarian and Appointment services.
- Improve authentication token storage for production environments.
- Configure HTTPS and restrict direct backend service exposure in production.
- Extend automated unit and integration testing.
- Implement appointment reminders and notifications.
- Configure automated CI/CD pipelines.
- Simplify first-time provisioning of external Docker network and database volumes.

## Team Responsibilities

| Team Member | Responsibilities |
|---|---|
| Mateja | User Service and Pet Service |
| Valentina | Veterinarian Service and Appointment Service |
| Teodora | Health Service, Frontend API and React frontend |

## Conclusion

PetCare demonstrates the implementation of a distributed application using microservices, REST APIs, independent databases, role-based authorization and containerized infrastructure.

The application provides an integrated environment for pet owners and veterinarians to manage pets, veterinary appointments and health records.
