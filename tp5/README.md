# 🚀 Spring + Hibernate Integration Project

> **A comprehensive web application showcasing the integration between Spring Framework and Hibernate ORM**

[![Java](https://img.shields.io/badge/Java-8%2B-orange)](https://www.oracle.com/java/)
[![Spring](https://img.shields.io/badge/Spring-Framework-green)](https://spring.io/)
[![Hibernate](https://img.shields.io/badge/Hibernate-ORM-blue)](https://hibernate.org/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-blue)](https://www.mysql.com/)

## 📋 Overview

This project demonstrates a complete **Spring MVC + Hibernate** application featuring:

✨ **Core Features:**
- 📦 Product & Category management with Many-to-One relationships
- 🗃️ Comprehensive DAO layer for database operations
- 🌐 Web interface built with JSP and Spring MVC
- 🚀 WAR deployment ready for Apache Tomcat
- 🧪 Full test coverage with JUnit

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Backend** | Java 8+ | Core programming language |
| **Framework** | Spring (Context, MVC, ORM, Transaction) | Application framework |
| **ORM** | Hibernate Core | Object-relational mapping |
| **Database** | MySQL Connector/J | Database connectivity |
| **Frontend** | JSTL + Servlet API | JSP templating |
| **Testing** | JUnit 4 + Spring Test | Unit testing |
| **Build** | Maven | Dependency management & packaging |

## 📁 Project Architecture

```
📦 src/
├── 🎯 main/
│   ├── ☕ java/com/example/
│   │   └── 🌐 web/
│   │       ├── ProductController.java    # MVC controller
│   │       └── WebConfig.java           # Spring configuration
│   └── 🌐 webapp/
│       └── WEB-INF/
│           ├── web.xml                  # Servlet configuration
│           └── views/
│               └── product/
│                   ├── list.jsp         # Product listing view
│                   └── add.jsp          # Product creation view
└── 🧪 test/
    └── ☕ java/com/example/dao/
        └── ProductDaoTest.java          # DAO unit tests
```

## ⚙️ Setup & Installation

### 🔧 Prerequisites

- **IDE:** IntelliJ IDEA (recommended) or Eclipse
- **Server:** Apache Tomcat 9.x
- **Database:** MySQL server with a dedicated database/schema

### 🗄️ Database Configuration

1. **Create your MySQL database:**
   ```sql
   CREATE DATABASE spring_hibernate_db;
   ```

2. **Configure connection settings:**
   - Update your `application.properties` or configuration class
   - Set database URL, username, and password
   - Ensure Hibernate can connect and create tables

3. **JSP Views Setup:**
   - Views are located under `/WEB-INF/views/`
   - Available views: `product/list.jsp`, `product/add.jsp`
   - Create `category/list.jsp` if using category listing

## 🏗️ Building the Application

### 🔨 Maven Build
```bash
# Clean and package (skip tests)
mvn clean package -DskipTests

# Full build with tests
mvn clean package
```
**Output:** WAR file generated in `target/` directory

### 🎯 IntelliJ IDEA Build
1. Navigate to **Build** → **Build Artifacts...**
2. Select your WAR artifact
3. Click **Build**

## 🚀 Deployment & Running

### 🐱 Tomcat Deployment (IntelliJ IDEA)

1. **Download & Extract Tomcat 9.x** (e.g., `C:\Tomcat`)

2. **Configure Run Configuration:**
   - **Run/Debug Configurations** → **Add (+)** → **Tomcat Server** → **Local**
   - Set Application Server path to your Tomcat folder

3. **Deployment Setup:**
   - **Deployment tab** → Add WAR artifact
   - Set Application context: `/spring-hibernate`

4. **Launch:**
   - Click **Run** (▶️)
   - Access: `http://localhost:8080/spring-hibernate/`

## 🌐 API Endpoints

| Method | Endpoint | Description | View |
|--------|----------|-------------|------|
| `GET` | `/products` | List all products | `product/list.jsp` |
| `GET` | `/products/add` | Show add product form | `product/add.jsp` |
| `POST` | `/products/add` | Create new product | Redirects to `/products` |
| `GET` | `/products/categories` | List categories | `category/list.jsp` |

## 🧪 Testing

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=ProductDaoTest
```

**Test Location:** `src/test/java/com/example/dao/ProductDaoTest.java`

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| **NoUniqueBeanDefinitionException** | Use `@Qualifier` to specify bean names (`productDaoImpl` vs `categoryDaoImpl`) |
| **"URI is not registered" Warning** | Add `http://xmlns.jcp.org/xml/ns/javaee` in **Settings** → **Languages & Frameworks** → **Schemas and DTDs** |
| **Maven Not Found** | Use IntelliJ's **Build Artifacts** instead of Maven CLI |
| **404 After Deployment** | Verify Application context matches URL paths (e.g., `/spring-hibernate`) |

## 🔒 Security & Best Practices

- 🚫 **Never commit database credentials** to version control
- 🔐 Use environment variables or IDE run configurations for sensitive data
- ✅ Ensure Hibernate DDL auto-settings are configured correctly for table creation
- 🛡️ Validate all user inputs and implement proper error handling

---
