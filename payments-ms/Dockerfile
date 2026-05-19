# Use official OpenJDK 25 image
FROM amazoncorretto:25.0.2

# Create app directory
WORKDIR /app

# Copy the jar from local target folder to container
COPY target/*.jar app.jar

# Expose Spring Boot port (default 8080)
EXPOSE 8083

# Run the jar
ENTRYPOINT ["java", "-jar", "app.jar"]
