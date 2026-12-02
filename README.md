# Spring Security Setup – Spring Boot
## Name: Hemanth A
## Register Number: 212223220035
## Project Overview

This project demonstrates the basic implementation of Spring Security in a Spring Boot application. It covers default authentication, login functionality, endpoint protection, and basic security configuration.

The main objective is to understand how Spring Security protects web applications from unauthorized access.

## Technologies Used

- Java 17
- Spring Boot 4.2.0
- Spring Security
- Spring Web
- Maven
- IntelliJ IDEA

## Project Structure

```text
SpringSecurityDemo/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/springsecuritydemo/
│       │       ├── SpringSecurityDemoApplication.java
│       │       ├── HomeController.java
│       │       └── SecurityConfig.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md
```

## Dependencies

The following dependencies are used:

- Spring Boot Starter Web
- Spring Boot Starter Security

Spring Security provides authentication and authorization features to protect application endpoints.

## Features

1. Spring Security integration with Spring Boot.
2. Default login page provided by Spring Security.
3. Username and password-based authentication.
4. Protection of application endpoints.
5. Public endpoint access using `permitAll()`.
6. Restricted endpoint access using `authenticated()`.

## Security Configuration

The `SecurityConfig.java` class configures application security using `SecurityFilterChain`.

```java
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form.permitAll());

        return http.build();
    }
}
```

### Security Rules

| Method | Description |
|---|---|
| `permitAll()` | Allows access without authentication |
| `authenticated()` | Requires user authentication |
| `formLogin()` | Enables the default login form |

## API Endpoints

| HTTP Method | Endpoint | Access |
|---|---|---|
| GET | `/` | Authenticated users |
| GET | `/public` | All users |


## Default Login Credentials

Spring Security generates a default password when the application starts.

| Field | Value |
|---|---|
| Username | user |
| Password | Generated password from console |

Find the generated password in the IntelliJ Run console.

## Testing

- Access `/` without logging in to verify authentication protection.
- Access `/public` to verify public endpoint access.
- Log in using the generated credentials.
- Access `/` again after successful authentication.

## Learning Outcomes

- Understanding Spring Security fundamentals.
- Learning authentication and authorization.
- Configuring HTTP security using `SecurityFilterChain`.
- Understanding public and protected endpoints.
- Integrating Spring Security into a Spring Boot project.

## Future Enhancements

- Custom login and registration pages.
- Database-based authentication using MySQL.
- Password encryption using BCrypt.
- UserDetailsService implementation.
- Role-based authorization.
- JWT authentication.

## Output

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9e331f23-b3e2-405c-9951-b73a2797391c" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0e0addd9-baea-45fb-b9ee-11d30b58220c" />
