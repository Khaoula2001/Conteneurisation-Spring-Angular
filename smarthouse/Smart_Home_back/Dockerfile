# Stage 1: Build with Maven
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY ./src ./src
RUN mvn -B -DskipTests clean package

# Stage 2: Create the final image (use eclipse-temurin 17 which is available)
FROM eclipse-temurin:17-jdk
VOLUME /tmp
ARG JAR_FILE=target/*.jar
# Copy the built jar from the builder stage
COPY --from=builder /app/target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
