FROM eclipse-temurin:11.0.33.1_1-jre-noble
WORKDIR /app
COPY --chown=10001:10001 target/microservice-demo-turbine-server-0.0.1-SNAPSHOT.jar app.jar
USER 10001:10001
CMD ["java", "-Xmx400m", "-Xms400m", "-jar", "app.jar"]
EXPOSE 8989
