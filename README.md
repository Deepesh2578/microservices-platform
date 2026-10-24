# Event-Driven E-Commerce Platform

4 Spring Boot microservices communicating via Kafka.

## Services
| Service | Port | Responsibility |
|---|---|---|
| user-service | 8081 | Auth, JWT |
| order-service | 8082 | Orders |
| payment-service | 8083 | Payments |
| notification-service | 8084 | Emails |

## Run
docker compose -f infra/docker-compose.yml up -d