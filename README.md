# pmrodrigues

Multi-module Spring Boot microservices project (2023–2024) exploring user management with **Keycloak**, event-driven email delivery with **Apache Kafka**, and deployment on **Docker Compose** and **Kubernetes**.

> Status: study project, no longer actively developed. The current reference project is [condominio-web](https://github.com/marsilvarodrigues/condominio-web).

## Modules

| Module | Responsibility |
| --- | --- |
| `users-schema-modules` | REST API for users, clients, addresses, phones and roles. Creates and updates users in Keycloak through the Admin API, and requests welcome emails. |
| `security` | Spring Security configuration with the Keycloak adapter, auditing (`AuditorAware`) and OAuth2 client-credentials for Feign calls between services. |
| `email-service` | Kafka consumer that renders Velocity templates and sends emails over SMTP, with a recoverer for failed records. |
| `common` | Shared validation (`@Email`, `@Password`, `@ValuesAllowed`), exception handlers, a generic `DataService`, Swagger configuration and helpers. |

## Stack

Java 18 · Spring Boot 2.7 · Spring Cloud OpenFeign · Spring Data JPA (Specifications) · Keycloak · Apache Kafka · PostgreSQL · Velocity · Prometheus + Pushgateway · Docker Compose · Kubernetes manifests · JUnit / Mockito

## Run locally

```bash
# infrastructure: Zookeeper, Kafka, PostgreSQL, Keycloak, mail server, Prometheus, Pushgateway
docker compose -f infrastructure/docker-compose.yaml up -d

# build and run the tests
mvn clean verify
```

Kubernetes manifests for PostgreSQL, Keycloak and the users service are in `infrastructure/kubernetes/`.

## Known limitations

- Uses the Keycloak Spring Boot adapter and the `legacy` Keycloak image, both deprecated by Keycloak. A current version would validate JWTs with Spring Security's OAuth2 Resource Server.
- Spring Boot 2.7 is out of open-source support; an upgrade would target Spring Boot 3 and Java 21.
