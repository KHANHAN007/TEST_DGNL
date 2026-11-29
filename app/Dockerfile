FROM gradle:8-jdk17-alpine AS build
USER root
WORKDIR /src
COPY . .
RUN chmod +x gradlew && ./gradlew --no-daemon bootJar

FROM bellsoft/liberica-runtime-container:jre-17-slim-musl
WORKDIR /app
COPY --from=build --chown=10001:10001 /src/build/libs/shoplite.jar /app/shoplite.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]