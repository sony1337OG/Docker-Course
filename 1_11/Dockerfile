FROM amazoncorretto:8

WORKDIR /usr/src/app

COPY mvnw* ./
COPY . .

RUN ./mvnw package
RUN chmod +x ./mvnw && ./mvnw package

EXPOSE 8080

CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]
