# ---- Build stage ----
FROM maven:3.9.9-eclipse-temurin-21 AS builder

USER root
# Install CA certificates so Maven can access HTTPS repos
RUN apt-get update && apt-get install -y ca-certificates && update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy pom.xml first to leverage Docker cache for dependencies
COPY pom.xml .

# Pre-fetch dependencies (with retry and timeout)
RUN mvn -B -e dependency:go-offline \
    -Dmaven.wagon.http.retryHandler.count=5 \
    -Dmaven.wagon.http.connectionTimeout=60000 \
    -Dmaven.wagon.http.timeout=60000

# Copy the rest of the project and build
COPY src ./src
RUN mvn -B clean package -DskipTests

# ---- Runtime stage ----
FROM eclipse-temurin:21-jdk AS runner

WORKDIR /app
COPY --from=builder /app/target/analytics-service-0.0.1-SNAPSHOT.jar ./app.jar

EXPOSE 4002
ENTRYPOINT ["java", "-jar", "app.jar"]
