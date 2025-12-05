# CI/CD Demo - Spring Boot Security Hardened Application

[![Java CI with Maven](https://github.com/Kinley-pal8/cicd-demo/workflows/Java%20CI%20with%20Maven/badge.svg)](https://github.com/Kinley-pal8/cicd-demo/actions)
[![Security Scan](https://github.com/Kinley-pal8/cicd-demo/workflows/Enhanced%20Security%20Scan/badge.svg)](https://github.com/Kinley-pal8/cicd-demo/actions)

A comprehensive CI/CD demonstration project built with Spring Boot 3.4.10 and Java 17, showcasing modern DevSecOps practices including automated security scanning, unit testing, and continuous integration via GitHub Actions and Snyk.

## 🚀 Features

- **Spring Boot 3.4.10** - Stable LTS version with regular security patches
- **Java 17 LTS** - Long-term support release with modern language features
- **RESTful API** - Multiple endpoints for health checks and data generation
- **Security-First Design** - Zero known CVEs through proactive dependency vulnerability scanning
- **Container Optimization** - Alpine-based Docker image (eclipse-temurin:17-jdk-alpine) for reduced attack surface
- **Comprehensive Testing** - JUnit 5 unit tests with JaCoCo code coverage analysis
- **Automated CI/CD** - GitHub Actions workflows with integrated Snyk and CodeQL scanning

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [API Endpoints](#api-endpoints)
- [Development](#development)
- [Security](#security)
- [Docker](#docker)
- [CI/CD Pipeline](#cicd-pipeline)
- [Testing](#testing)
- [Contributing](#contributing)

## 🏃‍♂️ Quick Start

### Prerequisites

- Java 17 or later
- Maven 3.8+
- Docker (optional)

### Local Development

1. **Clone the repository**

   ```bash
   git clone https://github.com/Kinley-pal8/cicd-demo.git
   cd cicd-demo
   ```

2. **Run the application**

   ```bash
   ./mvnw spring-boot:run
   ```

3. **Access the application**
   - Health Check: `http://localhost:8080/`
   - Version Info: `http://localhost:8080/version`
   - Sample Data: `http://localhost:8080/nations`

## 🔌 API Endpoints

| Endpoint      | Method | Description                    | Response Type     |
| ------------- | ------ | ------------------------------ | ----------------- |
| `/`           | GET    | Application health check       | Plain text status |
| `/version`    | GET    | Application version identifier | Version string    |
| `/nations`    | GET    | Random nation objects (10)     | JSON array        |
| `/currencies` | GET    | Random currency objects (20)   | JSON array        |

### Example Responses

**GET /nations**

```json
[
  {
    "nationality": "American",
    "capitalCity": "Washington D.C.",
    "flag": "🇺🇸",
    "language": "English"
  }
]
```

**GET /currencies**

```json
[
  {
    "name": "US Dollar",
    "code": "USD"
  }
]
```

## 🛠 Development

### Project Structure

```
src/
├── main/java/sg/edu/nus/iss/cicddemo/
│   ├── CicdDemoApplication.java          # Main application class
│   └── Controller/
│       └── DataController.java           # REST API controller
├── main/resources/
│   └── application.properties            # App configuration
└── test/java/                           # Unit tests
```

### Key Dependencies

- **Spring Boot Starter Web** - RESTful web service framework
- **DataFaker 2.4.0** - Secure, maintained test data generation (JavaFaker security replacement)
- **Jackson** - JSON serialization/deserialization
- **JUnit 5** - Modern Java testing framework
- **JaCoCo** - Code coverage analysis and reporting

### Building

```bash
# Clean and compile
./mvnw clean compile

# Run tests
./mvnw test

# Package application
./mvnw package

# Run with specific profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

## 🔒 Security

This project implements comprehensive security measures:

### Vulnerability Management

- **Zero Known CVEs** - All dependencies maintained at secure, patched versions
- **Continuous Scanning** - Snyk integration on every push via GitHub Actions
- **Minimal Container Image** - Alpine Linux base with reduced CVE surface area
- **Non-root Container Runtime** - Application runs with restricted OS-level privileges

### Recent Security Fixes

| CVE            | Component    | Fix                                | Status   |
| -------------- | ------------ | ---------------------------------- | -------- |
| CVE-2025-41249 | spring-core  | Upgrade to 6.2.11                  | ✅ Fixed |
| Multiple CVEs  | JavaFaker    | Replaced with DataFaker 2.4.0      | ✅ Fixed |
| Container CVEs | OpenJDK base | Switched to Eclipse Temurin Alpine | ✅ Fixed |

### Security Policy

The project maintains a `.snyk` policy file tracking all vulnerability remediations with expiration dates for continuous monitoring.

## 🐳 Docker

### Building the Image

```bash
# Build image
docker build -t cicd-demo:latest .

# Run container
docker run -p 8080:8080 cicd-demo:latest
```

### Image Details

- **Base Image**: `eclipse-temurin:17-jdk-alpine`
- **Size**: Optimized for minimal footprint
- **Security**: Non-root user, dumb-init process manager
- **Port**: Exposes 8080

### Docker Compose (Optional)

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
```

## 🔄 CI/CD Pipeline

### GitHub Actions Workflows

1. **Maven Build & Test** (`.github/workflows/maven.yml`)

   - Runs on push/PR to master
   - Java 17 with Eclipse Temurin
   - Maven test execution
   - Artifact caching

2. **Enhanced Security Scan** (`.github/workflows/enhanced-security.yml`)
   - Snyk vulnerability scanning
   - CodeQL analysis
   - SARIF report generation
   - Security artifact upload

### Pipeline Features

- **Automated Testing** - JUnit 5 tests execute on every push and pull request
- **SAST Security Scanning** - Snyk Code scans for application vulnerabilities
- **SCA Scanning** - Snyk SCA checks for vulnerable dependencies
- **Code Analysis** - CodeQL performs deep security analysis
- **Dependency Caching** - Maven cache optimization for faster builds
- **Sequential Validation** - Compile → Test → Security Scan → Artifact Upload workflow

## 🧪 Testing

### Running Tests

```bash
# Run all tests
./mvnw test

# Run with coverage
./mvnw test jacoco:report

# Run specific test
./mvnw test -Dtest=DataControllerTest
```

### Test Coverage

- **Unit Tests**: DataController and CicdDemoApplication context tests
- **Integration Tests**: Spring Boot application context initialization validation
- **Coverage Reporting**: JaCoCo generates detailed line and branch coverage metrics
- **Coverage Report Location**: `target/site/jacoco/index.html` (generated after `mvn test jacoco:report`)

### Test Structure

```
src/test/java/
├── CicdDemoApplicationTests.java        # Application context tests
└── DataControllerTest.java              # Controller endpoint tests
```

## 🤝 Contributing

### Development Workflow

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** changes (`git commit -m 'Add amazing feature'`)
4. **Push** to branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Code Standards

- **Java 17 Features** - Leverage modern language capabilities (records, sealed classes, pattern matching where applicable)
- **Spring Boot Best Practices** - Follow Spring Framework conventions and component lifecycle management
- **Security-First Approach** - All dependencies must pass Snyk vulnerability checks before merge
- **Test Coverage** - Maintain minimum 80% code coverage via JaCoCo reports
- **Documentation** - Update README and code comments for all significant changes

### Security Requirements

- Execute `./mvnw dependency:tree` to audit dependency tree before commits
- Verify all Snyk scans pass (Code, SCA, and Container scans) before merging
- Document any policy exceptions in `.snyk` file with expiration dates
- Follow OWASP Secure Coding Practices and Spring Security guidelines

## 📚 Additional Resources

- **Spring Boot Documentation**: https://spring.io/projects/spring-boot
- **DataFaker Documentation**: https://www.datafaker.net/
- **Snyk Security**: https://snyk.io/
- **GitHub Actions**: https://docs.github.com/en/actions

## 📄 License

This project is part of an educational CI/CD workshop demonstrating modern DevSecOps practices.

## 🏫 Academic Context

**Workshop**: CI/CD SAST/DAST Integration  
**Institution**: National University of Singapore (NUS)  
**Focus**: Practical integration of security scanning tools in CI/CD pipelines

---

**Version**: 1.0.0  
**Last Updated**: December 2025  
**Security Status**: ✅ All known vulnerabilities resolved  
**Java Version**: 17 LTS  
**Spring Boot Version**: 3.4.10
