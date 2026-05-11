# CleanAuth - ASP.NET Core Clean Architecture with CQRS and Identity

A modern .NET 8.0 implementation of Clean Architecture, CQRS pattern, and Identity for role and user management. This project provides a robust authentication and authorization system using SQL Server, Dapper, Entity Framework, AutoMapper, MediatR, and JWT tokens.

## 🚀 Features
- **Clean Architecture**: Separation of concerns with Domain, Application, Infrastructure, and API layers
- **CQRS Pattern**: Command Query Responsibility Segregation for better scalability
- **Identity Management**: Role-based access control (RBAC) with user and role management
- **JWT Authentication**: Secure token-based authentication with configurable expiry
- **RESTful API**: Well-structured API endpoints for authentication operations
- **SQL Server**: Reliable database with Entity Framework Core migrations
- **Dapper Integration**: High-performance data access for complex queries

## 🛠 Technologies Used
- ASP.NET Core 8.0
- C# 12
- Clean Architecture
- CQRS Pattern with MediatR
- ASP.NET Core Identity (Role and User Management)
- SQL Server
- Dapper
- Entity Framework Core
- AutoMapper
- JWT Authentication and Authorization
- Swagger/OpenAPI Documentation

## 📋 Prerequisites
- .NET 8.0 SDK
- SQL Server 2019 or later
- Visual Studio 2022 or VS Code

## 🔧 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/CleanAuth.git
   cd CleanAuth
   ```

2. Restore NuGet packages:
   ```bash
   dotnet restore
   ```

3. Configure your SQL Server connection in `appsettings.json`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=YourServerName;Database=CleanAuthDb;Trusted_Connection=True;MultipleActiveResultSets=True;TrustServerCertificate=True"
   }
   ```

4. Update JWT configuration in `appsettings.json`:
   ```json
   "Jwt": {
     "Key": "YourSuperSecretKeyHere",
     "Issuer": "CleanAuth",
     "Audience": "CleanAuthUsers",
     "ExpiryMinutes": 120
   }
   ```

5. Run database migrations:
   ```bash
   dotnet ef database update --project CleanAuth.Infrastructure
   ```

6. Build and run the API:
   ```bash
   dotnet run --project CleanAuth.Api
   ```

7. Access Swagger UI at: `https://localhost:7219/swagger`

## 📁 Project Structure
- **CleanAuth.Api**: Presentation layer with controllers and API endpoints
- **CleanAuth.Application**: Application layer with CQRS commands, queries, and business logic
- **CleanAuth.Domain**: Domain layer with entities and interfaces
- **CleanAuth.Infrastructure**: Infrastructure layer with data access and external services
- **CleanAuth.UnitTests**: Unit tests for the application

## 🔐 API Endpoints
- **POST /api/auth/register**: Register a new user
- **POST /api/auth/login**: User login and JWT token generation
- **POST /api/auth/refresh**: Refresh JWT token
- **GET /api/users**: Get all users (admin only)
- **PUT /api/users/{id}**: Update user profile
- **DELETE /api/users/{id}**: Delete user (admin only)
- **POST /api/roles**: Create a new role (admin only)
- **GET /api/roles**: Get all roles
- **PUT /api/roles/{id}**: Update role (admin only)
- **DELETE /api/roles/{id}**: Delete role (admin only)

## 🔒 Security Features
- Password hashing with ASP.NET Core Identity
- JWT token-based authentication
- Role-based authorization
- CORS configuration for frontend integration
- Secure connection string management

## 📝 Additional Notes
- Make sure to secure sensitive information such as connection strings and secret keys using environment variables or Azure Key Vault in production
- Update the CORS policy in `Program.cs` to match your frontend URL
- Consider implementing email verification for user registration
- Add rate limiting for API endpoints in production

## 🤝 Contributing
Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## 📄 License
This project is open source and available under the MIT License.

