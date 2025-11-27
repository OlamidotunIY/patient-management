# ---- Build stage ----
FROM maven:3.9.9-eclipse-temurin-21 AS builder

WORKDIR /app

# Copy only pom first to leverage Docker layer caching
COPY pom.xml .

# Pre-fetch dependencies (retry enabled, skip TLS hiccups)
RUN mvn dependency:go-offline -B

# Copy source and build the app
COPY src ./src
RUN mvn clean package

# ---- Runtime stage ----
FROM eclipse-temurin:21-jdk AS runner

WORKDIR /app

# Copy the compiled JAR from builder
COPY --from=builder /app/target/billing-service-0.0.1-SNAPSHOT.jar ./app.jar

EXPOSE 4001
EXPOSE 9001

ENTRYPOINT ["java", "-jar", "app.jar"]
