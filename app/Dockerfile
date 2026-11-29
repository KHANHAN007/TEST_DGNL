FROM gradle:8-jdk17-alpine AS build
USER root
WORKDIR /src
COPY . .
RUN chmod +x gradlew && ./gradlew --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shoplite && adduser -S -G shoplite shoplite
COPY --from=build --chown=shoplite:shoplite /src/build/libs/shoplite.jar /app/shoplite.jar
USER shoplite
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]