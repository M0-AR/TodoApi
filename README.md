# TodoApi - Comprehensive Documentation

Welcome to the **TodoApi** project. This repository contains a robust, scalable, and well-structured RESTful Web API built with **ASP.NET Core 5.0**. It serves as a foundational template for task management systems, demonstrating modern C# development practices and clean architectural patterns.

---

## 🚀 Project Overview & Business Value

In today's fast-paced digital environment, task management is crucial for productivity. The **TodoApi** provides a reliable backend service to manage todo lists efficiently.

### Key Business Benefits:
- **Efficiency**: Streamlined API for creating, updating, and tracking tasks.
- **Scalability**: Built on .NET 5, ensuring high performance and the ability to handle growing loads.
- **Interoperability**: Standard RESTful endpoints allow easy integration with any frontend (web, mobile, or desktop).
- **Rapid Prototyping**: Uses an in-memory database for quick development cycles without the overhead of database management.

---

## 🛠 Technical Deep Dive

The project leverages the latest capabilities of the **ASP.NET Core** ecosystem.

### Technology Stack:
- **Language**: C# 9.0
- **Framework**: .NET 5.0
- **ORM**: Entity Framework Core 5.0
- **Database**: In-Memory Database (for development/testing)
- **API Style**: RESTful

### Architectural Patterns:
- **Model-View-Controller (MVC)**: Decouples business logic, data, and presentation.
- **Dependency Injection (DI)**: Extensively used for managing service lifecycles (e.g., `TodoContext`).
- **Asynchronous Programming**: Utilizes `async/await` for non-blocking I/O operations, enhancing throughput.

---

## 📖 API Documentation

The API exposes two main controllers:

### 1. TodoItems Controller (`api/TodoItems`)
Manages the lifecycle of todo items.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/TodoItems` | Retrieves a list of all todo items. |
| **GET** | `/api/TodoItems/{id}` | Retrieves a specific todo item by ID. |
| **POST** | `/api/TodoItems` | Creates a new todo item. |
| **PUT** | `/api/TodoItems/{id}` | Updates an existing todo item. |
| **DELETE** | `/api/TodoItems/{id}` | Deletes a todo item. |

### 2. WeatherForecast Controller (`/WeatherForecast`)
A sample endpoint providing mock weather data, useful for verifying API health and connectivity.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/WeatherForecast` | Returns a 5-day weather forecast. |

---

## 📊 Data Architecture

### TodoItem Model
The core entity representing a task in the system.
- `long Id`: Unique identifier.
- `string Name`: The description of the task.
- `bool IsComplete`: Status flag indicating if the task is finished.

### TodoContext
The Entity Framework database context responsible for interacting with the data store. It is configured in `Startup.cs` to use `UseInMemoryDatabase("TodoList")`.

---

## 🏁 Getting Started

### Prerequisites:
- [.NET 5.0 SDK](https://dotnet.microsoft.com/download/dotnet/5.0)
- Visual Studio 2019 (v16.8+) or VS Code

### Setup & Execution:
1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd TodoApi
   ```
2. **Restore dependencies**:
   ```bash
   dotnet restore
   ```
3. **Run the application**:
   ```bash
   dotnet run --project TodoApi
   ```
4. **Access the API**:
   The application will be available at `http://localhost:5000`.

---

## 📂 Project Structure

```text
.
├── TodoApi.sln               # Visual Studio Solution file
├── TodoApi/                  # Main Project Directory
│   ├── Controllers/          # API Endpoint Logic
│   │   ├── TodoItemsController.cs
│   │   └── WeatherForecastController.cs
│   ├── Models/               # Data Entities and DB Context
│   │   ├── TodoContext.cs
│   │   └── TodoItem.cs
│   ├── Properties/           # Environment and Launch Settings
│   │   └── launchSettings.json
│   ├── Program.cs            # Application Entry Point
│   ├── Startup.cs            # Middleware and Service Configuration
│   ├── TodoApi.csproj        # Project Configuration and Dependencies
│   └── WeatherForecast.cs    # Sample Data Model
├── .gitignore                # Git Exclusion Rules
└── README.md                 # Project Documentation
```

---

## 🔮 Future Roadmap
- [ ] Implement Persistent Storage (SQL Server/PostgreSQL).
- [ ] Add User Authentication & Authorization (JWT).
- [ ] Enable Swagger UI for interactive API exploration.
- [ ] Implement Unit and Integration Tests.

---
*Created with ❤️ by the TodoApi Team.*
