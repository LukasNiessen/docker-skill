# Java and JVM Images

Use this reference for Java, JVM, Maven, Gradle, Spring Boot, JRE/JDK split, and layered jars.

## Baseline

- build with JDK, run with JRE where possible
- use Maven/Gradle cache carefully
- prefer explicit Java versions
- consider Spring Boot layered jars for cache efficiency
- set memory flags with container awareness

## Pattern

```dockerfile
FROM eclipse-temurin:21-jdk-jammy AS build
WORKDIR /src
COPY pom.xml ./
RUN mvn -B dependency:go-offline
COPY . .
RUN mvn -B package -DskipTests

FROM eclipse-temurin:21-jre-jammy AS runtime
WORKDIR /app
COPY --from=build /src/target/app.jar app.jar
RUN useradd --create-home --uid 10001 appuser
USER 10001:10001
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## LLM Mistakes

- shipping full JDK when JRE is enough
- copying Maven cache into runtime
- no non-root user
- ignoring container memory behavior

