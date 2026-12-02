
# 🎬 Movie Management REST API

A RESTful API built with ASP.NET Core 8 to manage movies and their related information, including actors, producers, genres, and reviews. The application follows a layered architecture and provides authentication, data validation, and movie poster storage.

## 🚀 Features

- **Movie Management:** Create, retrieve, update, and delete movies, with optional filtering by release year.
- **Actor Management:** Manage actor details and associate multiple actors with movies.
- **Producer Management:** Maintain producer information and link producers to movies.
- **Genre Management:** Manage movie genres and support multiple genres per movie.
- **Review Management:** Create and manage movie reviews.
- **Authentication:** User registration and login using JWT-based authentication.
- **Poster Upload:** Upload and store movie poster images using Supabase Storage.
- **Input Validation:** Validate incoming requests using dedicated service-level validation logic.
- **Global Exception Handling:** Handle application exceptions through a centralized exception handler.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| C# | Programming language |
| ASP.NET Core 8 | Web API development |
| SQL Server | Relational database |
| Dapper | Database access |
| AutoMapper | Object mapping |
| JWT Bearer | Authentication |
| Supabase Storage | Movie poster storage |
| Swagger / OpenAPI | API documentation and testing |

## 🏗️ Architecture

The application follows a layered architecture to separate API handling, business logic, and database operations.

```text
Controllers
    ↓
Services
    ↓
Repositories
    ↓
SQL Server
```

### Project Structure

```text
MovieAPI/
│
├── Controllers/
│   ├── ActorsController.cs
│   ├── AuthController.cs
│   ├── GenresController.cs
│   ├── MoviesController.cs
│   ├── ProducersController.cs
│   └── ReviewsController.cs
│
├── Models/
│   ├── DB/
│   ├── Request/
│   └── Response/
│
├── Repositories/
│   ├── Interfaces/
│   └── Repository Classes
│
├── Services/
│   ├── Interfaces/
│   ├── Exceptions/
│   └── Service Classes
│
├── Helper/
│   └── ApplicationMapper.cs
│
├── GlobalExceptionHandler.cs
├── Program.cs
├── Startup.cs
└── MovieAPI.csproj
```

## 📸 Screenshots

### Swagger API Documentation

<!-- Add your Swagger UI screenshot below -->

![Swagger API Documentation](images/SwaggerAPI_Documentation.png)

### Movie API Response

<!-- Add a screenshot showing the movie API response -->

![Movie API Response](images/MovieResponse.png)

### Create Movie API

<!-- Add a screenshot showing the create movie request and response -->

![Create Movie API](images/MovieCreation.png)

### Authentication API

<!-- Add a screenshot showing the login API response -->

![Authentication API](images/Authentication.png)

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- .NET 8 SDK
- SQL Server
- Visual Studio 2022 or Visual Studio Code
- Supabase account for poster storage

### 1. Clone the Repository

```bash
git clone https://github.com/NithinKumarHS/MovieAPI.git
```

### 2. Navigate to the Project Directory

```bash
cd MovieAPI
```

### 3. Configure Application Settings

Configure the required database connection, JWT settings, and Supabase Storage credentials using your local application configuration.

Use placeholders for sensitive values and do not commit actual credentials.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "YOUR_SQL_SERVER_CONNECTION_STRING"
  },
  "Jwt": {
    "Issuer": "YOUR_ISSUER",
    "Audience": "YOUR_AUDIENCE",
    "Key": "YOUR_SECRET_KEY"
  },
  "Supabase": {
    "Url": "YOUR_SUPABASE_URL",
    "Key": "YOUR_SUPABASE_KEY"
  }
}
```

*Refer to the application's configuration and service registration for the exact setting names expected by the project.*

### 4. Run the Application

```bash
dotnet restore
dotnet build
dotnet run
```

### 5. Explore the API

Once the application is running, open the Swagger UI endpoint configured for the application to explore and test the available API endpoints.

## 🔐 Authentication

The API includes user registration and login functionality using JWT tokens.

- Register a new user.
- Log in using the registered credentials.
- Receive a JWT token after successful login.
- Use the token for endpoints that require authorization.

**Note:** Review and strengthen password handling and endpoint authorization before deploying the application in a production environment.

## 🧩 Key Implementation Details

- Organized the application using Controllers, Services, and Repositories.
- Used Dapper for database operations and SQL Server stored procedures for movie-related operations.
- Separated database entities, request models, and response models.
- Used AutoMapper to simplify object mapping.
- Implemented custom validation exceptions for different application modules.
- Integrated Supabase Storage for movie poster uploads.
- Implemented centralized exception handling.

## 🔮 Future Improvements

- Implement secure password hashing and verification.
- Review and enforce authorization consistently across protected endpoints.
- Add automated unit and integration tests.
- Improve API documentation with detailed request and response examples.
- Add pagination and sorting for movie listings.

## 👨‍💻 Author

**Nithin Kumar H S**

- GitHub: [NithinKumarHS](https://github.com/NithinKumarHS)
- LinkedIn: [nithinkumarhs](https://www.linkedin.com/in/nithinkumarhs/)
