# Stage 1: Build application
FROM maven:3.9.9-eclipse-temurin-21-jammy AS BUILD_IMAGE

COPY . /root/Docker-Compose-Multiservice-App/

RUN cd /root/Docker-Compose-Multiservice-App && mvn clean install -DskipTests

# Stage 2: Deploy application
FROM tomcat:9-jdk21

RUN rm -rf /usr/local/tomcat/webapps/*

COPY --from=BUILD_IMAGE /root/Docker-Compose-Multiservice-App/target/digiprofile-v2.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
