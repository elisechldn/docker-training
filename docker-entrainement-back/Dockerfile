FROM eclipse-temurin:21-jdk AS builder 
WORKDIR /server

COPY pom.xml .
COPY . .

RUN ./mvnw clean package && \
    mvn clean package -DskipTests

FROM eclipse-temurin:21-jre-alpine

COPY --from=builder /server/target/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]