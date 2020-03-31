# Welcome to the rampup2020: mail2clients wiki!
The ramp-up's objective is to develop a continuous integration of the original application Mail2Clients. 

## Table of contents
- [Tools](#tools)
- [Configuration files](#configuration-files)
- [Code improvements](#code-improvements)
- [Pipeline](#pipeline)
- [Docker and Docker-compose](#docker-and-docker-compose)

## Tools
The technologies used for this project are:
- Docker: For a local deploy of the application.
- Docker-compose: For defining and running all the containers for Mail2clients.
- DroneCI: For the continuous integration.
<p align="center">
<img width="300" height="200" src="https://hoplasoftware.com/wp-content/uploads/2017/10/Dise%C3%B1o-sin-t%C3%ADtulo-62.png">
<img width="300" height="200" src="https://blog.ichasco.com/wp-content/uploads/2017/06/compose-1-1.png">
<img width="250" height="200" src="https://www.pngkit.com/png/full/92-920674_drone-logo-png-transparent-drone-ci-logo.png">
</p>

## Configuration files
### Database initial configuration
The following script is for the database initial configuration, it creates the table were the email logs were saved.
Initially, the owner of the table was emailboot that was a user not defined, so the owner of the table is admin_db.
```ALTER TABLE email_logger OWNER TO emailboot;```

[db_initial_script.sql](https://github.com/mnl359/rampup2020/blob/master/mail2clients/db_initial_script.sql)
```sh
CREATE TABLE IF NOT EXISTS email_logger (
  log_id            SERIAL                      NOT NULL,
  log_serial        VARCHAR(100)                NOT NULL,
  log_subject       VARCHAR(100)                NOT NULL,
  log_delivered     BOOL                        NOT NULL DEFAULT 'false',
  log_content       VARCHAR(2500)               NOT NULL,
  log_timestamp     TIMESTAMP WITHOUT TIME ZONE NOT NULL DEFAULT current_timestamp
) WITH (OIDS =FALSE);
ALTER TABLE email_logger OWNER TO admin_db;
DROP DATABASE postgres;
```
### Application properties
This files declare the application properties, where were saved the credentials for the different connection. The biggest changes are:
1. The credentials are managed by environment variables that have to be set before running the application.
```POSTGRES_USER, POSTGRES_PASSWORD, GMAIL_USER, and GMAIL_PASSWORD```
2. The credentials to connect and send the emails are not set here.

[application.properties](https://github.com/mnl359/rampup2020/blob/master/mail2clients/src/main/resources/application.properties)
```sh
#Database
database.username=${POSTGRES_USER}
database.password=${POSTGRES_PASSWORD}
...
#Email set from information
mail.host=smtp_mail2clients
mail.host.port=25
```
## Code improvements
### Logger Service Test
The unit test for the Logger service. This test send to the function that gets emails by serial of the logger service a null serial; the expected output is 0. However, it compared the size recived with 1.

[LoggerServiceTest.java](https://github.com/mnl359/rampup2020/blob/master/mail2clients/src/test/java/mail2clients/logger/service/LoggerServiceTest.java)

```assertEquals(1,listSize,"Esperaba una lista de tamaño cero");```
=> ```assertEquals(0,listSize,"Esperaba una lista de tamaño cero");```
### RestMail class
This class collects the information for the email. The first "error" was that session was assignment twice so the second assignment has no effect. The second is that when the email information was sent to the database the content was changed to "Email build and send to SMTP".

[RestMail.java](https://github.com/mnl359/rampup2020/blob/master/mail2clients/src/main/java/mail2clients/rest/RestMail.java)
```java
javax.mail.Session = session = session = javax.mail.Session.getInstance(props,
                    new javax.mail.Authenticator() {
                        protected PasswordAuthentication getPasswordAuthentication() {
                            return new PasswordAuthentication(smtpProperties.getUsername(), smtpProperties.getPassword());
                        }
                    });
// ...
loggerService.addEmailLog(response.getSerial(), subject, true, "Email build and send to SMTP");
```

=>

```java
javax.mail.Session session = javax.mail.Session.getInstance(props,
                    new javax.mail.Authenticator() {
                        protected PasswordAuthentication getPasswordAuthentication() {
                            return new PasswordAuthentication(smtpProperties.getUsername(), smtpProperties.getPassword());
                        }
                    });
// ...
loggerService.addEmailLog(response.getSerial(), subject, true, content);
```

## Pipeline
The pipeline was defined by the following steps:

- **Clone:** 
- **Build application:**
- **Build docker web image:**
- **Build docker database image:** 

## Docker and Docker-compose
In the beginning, the application needs a Tomcat server, a Postgres database and, an SMTP server to function. Also, it uses Maven to compile and run tests. In this case, we use Maven, Docker and Docker-compose to deploy the original application.
```sh
version: "3"
services:
    web:
        container_name: web
        image: tomcat:9
        ports: 
            - 8080:8080
        depends_on: 
            - database
            - smtp
    database:
        container_name: postgres
        image: postgress:12.2-alpine
        environment:
            POSTGRES_USER: ${POSTGRES_USER}
            POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    smtp:
        container_name: smtp_mail2clients
        image: namshi/smtp
        restart: always
        environment: 
            GMAIL_USER: ${GMAIL_USER}
            GMAIL_PASSWORD: ${GMAIL_PASSWORD}
```