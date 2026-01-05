FROM eclipse-temurin:17-jdk

ENV MONGO_DB_USERNAME=admin \
	MONGO_DB_PWD=secret

# Set working directory in container
WORKDIR /app

# Copy the jar file built locally (replace with your jar name)
COPY target/tms-app-0.0.1-SNAPSHOT.jar tms-app.jar

# Expose the port your Spring Boot app runs on
EXPOSE 8082

# Run the Spring Boot application
ENTRYPOINT ["java", "-jar", "tms-app.jar"]