# Hibernate Relational Mapping

A comprehensive Spring Boot application demonstrating various Hibernate ORM relational mapping strategies including One-to-One, One-to-Many, and Many-to-Many relationships.

## 🎯 Project Overview

This project demonstrates the implementation of Hibernate ORM relational mapping concepts in a Spring Boot application. It showcases different types of relationships between entities such as Student, Course, Laptop, and Address, providing practical examples of how to handle complex database relationships using Hibernate annotations and JPA.

## ✨ Features

- **One-to-One Mapping**: Student ↔ Laptop relationship
- **One-to-Many Mapping**: Student → Address relationship  
- **Many-to-Many Mapping**: Student ↔ Course relationship
- **CRUD Operations**: Complete Create, Read, Update, Delete functionality
- **Repository Pattern**: Clean data access layer implementation
- **Service Layer**: Business logic separation
- **RESTful API**: Well-structured REST endpoints
- **Configuration Management**: YAML-based configuration

## 🏗️ Architecture

The application follows a layered architecture pattern:

```
┌─────────────────┐
│   Controller    │ ← REST API Layer
├─────────────────┤
│    Service      │ ← Business Logic Layer
├─────────────────┤
│   Repository    │ ← Data Access Layer
├─────────────────┤
│    Entity       │ ← Domain Model Layer
└─────────────────┘
```

## 🔗 Entity Relationships

### Student Entity (Core Entity)
- **One-to-One** with Laptop: Each student can have one laptop
- **One-to-Many** with Address: Each student can have multiple addresses
- **Many-to-Many** with Course: Students can enroll in multiple courses

### Relationship Diagram
```
Student ──────── Laptop (1:1)
   │
   ├──────── Address (1:N)
   │
   └──────── Course (M:N)
```

## 🛠️ Technologies Used

- **Java** - Programming language
- **Spring Boot** - Application framework
- **Hibernate** - ORM framework
- **JPA** - Java Persistence API
- **Maven** - Dependency management
- **YAML** - Configuration management
- **H2/MySQL/PostgreSQL** - Database options

## 📁 Project Structure

```
hibernate-relational-mapping/
├── .idea/                          # IDE configuration files
├── src/
│   └── main/
│       ├── java/
│       │   └── edu/icet/orm/
│       │       ├── controller/
│       │       │   └── StudentController.java    # REST endpoints
│       │       ├── Entity/
│       │       │   ├── AddressEntity.java       # Address domain model
│       │       │   ├── CourseEntity.java        # Course domain model
│       │       │   ├── LaptopEntity.java        # Laptop domain model
│       │       │   └── StudentEntity.java       # Student domain model
│       │       ├── Repository/
│       │       │   └── StudentRepository.java   # Data access layer
│       │       ├── Service/
│       │       │   └── StudentService.java      # Business logic layer
│       │       └── Main.java                    # Application entry point
│       └── resources/
│           └── application.yml                  # Application configuration
├── .gitignore                                   # Git ignore rules
└── pom.xml                                      # Maven dependencies
```

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Java 21+** (OpenJDK or Oracle JDK)
- **Maven 3.6+**
- **IDE** (IntelliJ IDEA, Eclipse, or VS Code)
- **Database** (H2 for development, MySQL/PostgreSQL for production)

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yasith-1/hibernate-relational-mapping.git
   cd hibernate-relational-mapping
   ```

2. **Install dependencies**
   ```bash
   mvn clean install
   ```

3. **Configure database** (see Configuration section)

4. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

The application will start on `http://localhost:8080`

## ⚙️ Configuration

### Database Configuration (application.yml)

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
    username: sa
    password: password
  
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.H2Dialect
        format_sql: true
  
  h2:
    console:
      enabled: true
```

### For MySQL Configuration:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/hibernate_demo
    username: your_username
    password: your_password
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
```

## 🔧 Usage

### Example Entity Relationships

```java
// One-to-One: Student-Laptop
@OneToOne(cascade = CascadeType.ALL)
@JoinColumn(name = "laptop_id")
private LaptopEntity laptop;

// One-to-Many: Student-Address  
@OneToMany(mappedBy = "student", cascade = CascadeType.ALL)
private List<AddressEntity> addresses;

// Many-to-Many: Student-Course
@ManyToMany
@JoinTable(
    name = "student_course",
    joinColumns = @JoinColumn(name = "student_id"),
    inverseJoinColumns = @JoinColumn(name = "course_id")
)
private List<CourseEntity> courses;
```

## 🗄️ Database Schema

The application creates the following main tables:
- `student` - Student information
- `laptop` - Laptop details
- `address` - Address information
- `course` - Course details
- `student_course` - Junction table for many-to-many relationship

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📚 Learning Resources

- 📖 [Hibernate Documentation](https://hibernate.org/orm/documentation/)
- 🍃 [Spring Boot JPA Guide](https://spring.io/guides/gs/accessing-data-jpa/)
- 🔗 [JPA Relationships](https://www.baeldung.com/jpa-hibernate-associations)

## 👤 Author

**Your Name**
- 🐙 GitHub: https://github.com/yasith-1
- 📧 Email: yasithprabaswara1@gmail.com

---

⭐ **If you found this project helpful, please consider giving it a star!** ⭐
