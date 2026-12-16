# Student Management System

A full-stack web application developed using **Java, Spring Boot, Spring Data JPA, Hibernate, MySQL, and React.js** to manage student records efficiently.

The application provides RESTful APIs for performing CRUD operations and offers a React-based user interface for managing student information.

## Features

- Add new student records.
- View all student records.
- Search students by ID and name.
- Update existing student details.
- Delete student records.
- Sort students based on marks.
- Pagination for student records.
- Input validation to maintain data accuracy.
- Duplicate student ID prevention.
- Centralized exception handling.
- React-based user interface integrated with Spring Boot REST APIs.

## Technologies Used

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- RESTful APIs
- Maven

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Vite

### Database
- MySQL

### Tools
- IntelliJ IDEA
- Visual Studio Code
- Git and GitHub
- Postman

## Backend Architecture

The backend follows a layered architecture to maintain separation of concerns, improve code organization, and make the application easier to maintain.

```text
        Client Request
              |
              v
       Controller Layer
              |
              v
        Service Layer
              |
              v
       Repository Layer
              |
              v
        MySQL Database
```

### Layer Responsibilities

- **Controller Layer:** Handles incoming HTTP requests and returns API responses.
- **Service Layer:** Contains business logic and application operations.
- **Repository Layer:** Performs database operations using Spring Data JPA.
- **Entity Layer:** Represents student data and maps it to database tables.
- **Exception Handling:** Handles application exceptions and returns appropriate error responses.

## Project Structure

```text
student-management-system/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── org/example/studentmanagement/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── student-frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .gitignore
└── README.md
```

## API Endpoints

The backend exposes RESTful endpoints for student management.

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve student records |
| GET | `/api/students/{id}` | Retrieve student by ID |
| POST | `/api/students` | Add a new student |
| PUT | `/api/students/{id}` | Update student details |
| DELETE | `/api/students/{id}` | Delete student |

*Note: Verify the exact endpoint paths against StudentController.java before publishing this section.*

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Java JDK
- Maven
- MySQL
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pujagouda/student-management-system.git

cd student-management-system
```

### 2. Configure the Database

1. Start your MySQL server.
2. Create the required database.
3. Open `src/main/resources/application.properties`.
4. Configure the database URL, username, and password according to your local MySQL setup.

Do not upload your actual database password or other credentials to GitHub.

### 3. Run the Backend

Open a terminal in the project root directory.

```bash
mvn spring-boot:run
```

Alternatively, on Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Run the Frontend

Open another terminal.

```bash
cd student-frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

## Application Workflow

1. The user interacts with the React frontend.
2. React sends HTTP requests to the Spring Boot REST APIs.
3. The Controller receives and processes incoming requests.
4. The Service layer handles business logic.
5. The Repository layer communicates with the MySQL database using Spring Data JPA.
6. The backend returns responses to the frontend.

## Future Enhancements

- Implement user authentication and authorization.
- Add role-based access control.
- Improve automated unit and integration testing.
- Enhance the user interface and application security.

## Author

**Puja Gouda**

MCA Graduate | Java Developer

- GitHub: https://github.com/pujagouda
- LinkedIn: https://linkedin.com/in/pujagouda21

## License

This project is developed for learning and educational purposes.
