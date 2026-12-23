# chitti-robo-spring-boot
# Chitti-ROBO — Spring Boot Core & DI Demo

A beginner-friendly **Spring Boot** project demonstrating Inversion of Control (IoC), Dependency Injection, Java-based `@Bean` configuration, and reading properties from `application.properties` using both `@Value` and `Environment`.

Inspired by the classic "Chitti the Robot" red/green chip concept, the application wires a `Chip` bean into a `Robot` component (`Chitti-ROBO`) and checks whether it is safe to activate!

## 🛠️ Tech Stack
- **Java:** 17
- **Spring Boot:** 4.0.9
- **Build Tool:** Maven
- **Dependencies:** `spring-boot-starter`, `spring-boot-starter-test`

## How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Utkarsh-FSD/chitti-robo-spring-boot.git](https://github.com/Utkarsh-FSD/chitti-robo-spring-boot.git)


## 📂 Project Structure
```text
SpringBootFirst/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   ├── com/
        │   │   └── SpringBootFirstApplication.java   # Main class & @Bean definition for Chip
        │   └── com/component/
        │       ├── Chip.java                         # POJO representing the robot's chip
        │       └── Robot.java                        # @Component("Chitti-ROBO") with activation logic
        └── resources/
            └── application.properties                # Externalized Robot & Chip configuration
