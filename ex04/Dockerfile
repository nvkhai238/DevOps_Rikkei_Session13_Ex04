FROM eclipse-temurin:17-jre-alpine
COPY build/libs/ecommerce-api.jar /app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "/app.jar"]
