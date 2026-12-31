# ToDoList — layered ASP.NET Core API prototype

Small .NET 7 experiment for task CRUD and repository-level testing. The focus is separation of data operations and service logic rather than a production task management product.

## Source and architecture
- [ToDoList/Program.cs](ToDoList/Program.cs): dependency injection, EF Core SQL Server and controller mapping.
- [ToDoList/Repository/IRerpository.cs](ToDoList/Repository/IRerpository.cs): generic repository contract and asynchronous item CRUD implementation.
- [TodoListApp.UnitTest](TodoListApp.UnitTest): NUnit/Moq test project, including repository tests for adding, retrieving and deleting items.

## Reproduce / inspect
Restore/build `ToDoList/ToDoList.csproj` with the .NET 7 SDK; configure a disposable SQL Server database before running. Execute `dotnet test TodoListApp.UnitTest/TodoListApp.UnitTest.csproj` to validate test behavior. No tests or runtime were executed for this review. Authentication, UI and other enhancements in the original roadmap are not claimed as implemented.

**Engineering value:** testable repository interfaces, async data access and dependency injection.

## Original project notes and roadmap

# ToDoList

Welcome to the ToDoList project! This is a simple project for managing your tasks and to-dos.

## Project Architecture

This project follows a simplified N-Layer architecture for better organization and maintainability. The key layers include:

1. **Presentation Layer**:
   - Responsible for user interaction and user interface components.
   - Includes web pages, forms, and user interfaces.
   - Communicates with the business logic layer to request and display data.

2. **Business Logic Layer**:
   - Contains the core application logic and rules.
   - Processes requests from the presentation layer.
   - Manages data processing, calculations, and business rules.

3. **Data Access Layer**:
   - Handles data storage and retrieval.
   - Communicates with the database or data storage system.
   - Performs CRUD (Create, Read, Update, Delete) operations.

4. **Database Layer** (Optional):
   - Represents the physical database system.
   - Stores and manages data using a relational database management system (e.g., SQL Server, MySQL).

## TODO

Here is a list of tasks and improvements that need to be addressed in the project:

- **Apply Testing for Services and Repositories**: Implement unit and integration tests for the services and repositories to ensure the reliability and correctness of your application.

- **Add Logger**: Integrate a logging system to keep track of important events and errors within the application. This will help with debugging and monitoring.

- **Implement Tier-3 Layer Architecture**: Refactor the application to follow a Tier-3 (or three-tier) architecture, separating presentation, business logic, and data access layers for improved maintainability and scalability.

- **Add Authentication and Authorization**: Enhance the security of the application by implementing authentication and authorization mechanisms to control user access and protect sensitive data.

- **Enhance User Interface**: Improve the user interface to provide a better user experience, including responsive design and accessibility features.

- **Implement Task Categories**: Allow users to categorize tasks, making it easier to organize and prioritize their to-dos.

- **Add Notifications**: Implement notifications or reminders to alert users about upcoming tasks or deadlines.

Feel free to contribute and tackle these tasks to make ToDoList even better!

## Getting Started

To get started with this project, follow the installation instructions in the [Getting Started](getting-started.md) guide.

## Documentation

For detailed documentation on how to use the ToDoList application, refer to the [Documentation](docs/) folder.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

