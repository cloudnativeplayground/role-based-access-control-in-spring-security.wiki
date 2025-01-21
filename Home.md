# Role-Based Access Control in Spring Security - Wiki

## Overview
This project is an open-source Java application designed to provide secure endpoints and implement role-based access control (RBAC) using Spring Security. The application features role management, endpoint protection, and custom authentication, with a focus on annotations like `@PreAuthorize` and integration with MySQL.

Hosted at: [[GitHub Repository](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security)](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security)

## Features
- **Role Management**: Create, update, and manage user roles.
- **Endpoint Protection**: Secure REST endpoints using role-based access control.
- **Custom Authentication**: Implement custom authentication logic with Spring Security.
- **Annotations**: Utilize Spring Security annotations like `@PreAuthorize` for fine-grained access control.
- **Database Integration**: MySQL is used for storing user and role information.

## Getting Started
### Prerequisites
- Java 17 or later
- Maven 3.6+
- MySQL 8.0+
- IDE (e.g., IntelliJ IDEA or Eclipse)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security.git
   ```
2. Navigate to the project directory:
   ```bash
   cd role-based-access-control-in-spring-security
   ```
3. Configure the database in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/rbac_db
   spring.datasource.username=root
   spring.datasource.password=yourpassword
   spring.jpa.hibernate.ddl-auto=update
   ```
4. Build the project:
   ```bash
   mvn clean install
   ```
5. Run the application:
   ```bash
   mvn spring-boot:run
   ```

### Default Roles and Users
The application seeds the following roles and users:
- Roles: `ADMIN`, `USER`
- Default Admin:
  - Username: `admin`
  - Password: `admin`

## Project Structure
```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── cloudnativeplayground/
│   │           └── rbac/
│   │               ├── config/          # Spring Security configurations
│   │               ├── controller/      # REST controllers
│   │               ├── entity/          # JPA entities
│   │               ├── repository/      # JPA repositories
│   │               ├── service/         # Business logic
│   │               └── Application.java # Main application class
│   └── resources/
│       ├── application.properties       # Application configuration
│       └── data.sql                     # Seed data
└── test/
    └── java/
        └── com/
            └── cloudnativeplayground/
                └── rbac/                # Unit and integration tests
```

## Contribution Guidelines
We welcome contributions! Please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bug fix:
   ```bash
   git checkout -b feature-name
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add feature description"
   ```
4. Push to your fork:
   ```bash
   git push origin feature-name
   ```
5. Open a pull request on the main repository.

## License
This project is licensed under the GNU General Public License v3. See the [[LICENSE](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security/blob/main/LICENSE)](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security/blob/main/LICENSE) file for details.

## Author
- **Aditya Pratap Bhuyan**
  - Senior Architect, Developer, Instructor, and Author
  - [[LinkedIn Profile](https://linkedin.com/in/adityabhuyan)](https://linkedin.com/in/adityabhuyan)

For more details, visit the [[GitHub Repository](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security)](https://github.com/cloudnativeplayground/role-based-access-control-in-spring-security).