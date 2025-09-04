###########################################
# Stage 1: Build the application (Builder)
###########################################
FROM maven:3.9-eclipse-temurin-17-alpine AS builder
WORKDIR /app

# Copy the pom.xml first (creates a cached layer for dependencies)
COPY ./spring-petclinic/pom.xml .
# Download dependencies
RUN mvn dependency:go-offline

# Copy the source code
COPY ./spring-petclinic .
# Package the application
RUN mvn package -DskipTests

###########################################
# Stage 2: Run the application (Runtime)
###########################################
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Copy ONLY the built JAR from the builder stage
COPY --from=builder /app/target/*.jar app.jar

# Expose the port
EXPOSE 8080

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]