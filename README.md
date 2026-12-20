# 🏫 Faculty System: Event-Driven Microservices with Kafka & Docker

A small event-driven system for managing faculty courses, built as two **Spring Boot** microservices that talk through **Apache Kafka**, persist to **MySQL**, and run in **Docker** containers. The APIs are tested with **Postman**.

## 🧩 Architecture

```
            POST / PUT / DELETE                              GET
 Postman ──────────────────────► Producer (admin) :8080    Postman ◄──────── Consumer (instructor) :8081
                                        │                                          ▲
                                        │ publishes Course events                  │ reads
                                        ▼                                          │
                              Kafka topic "coursesTopic" ──── consumed by ───► Consumer ──► MySQL (coursesDb)
```

- **Producer service** (`Producer-Application`, port 8080): receives course requests and publishes each one to Kafka with its operation type (`post`, `update`, `delete`).
- **Kafka + ZooKeeper** (`dockercompose.yml`): the message broker between the two services, on the `faculty-net` Docker network.
- **Consumer service** (`Consumer-Application`, port 8081): listens to `coursesTopic`, applies each operation to MySQL with Spring Data JPA, and exposes read endpoints.

## 🔌 API

| Service | Method | Endpoint | What it does |
|---|---|---|---|
| Producer | `POST` | `/facultySystem/addCourse` | publish a new course |
| Producer | `PUT` | `/facultySystem/updateCourse` | publish a course update |
| Producer | `DELETE` | `/facultySystem/deleteCourse` | publish a course deletion |
| Consumer | `GET` | `/facultySystem/list` | list all courses from the database |
| Consumer | `GET` | `/facultySystem/course/{id}` | get one course by id |

## 🛠️ Tech stack

Java 17 · Spring Boot 3 · Spring Kafka · Spring Data JPA · MySQL 8 · Apache Kafka · ZooKeeper · Docker · Docker Compose · Maven · Postman

## 🚀 Run it

1. **Start Kafka and ZooKeeper**
   ```bash
   docker-compose -f dockercompose.yml up -d
   ```
2. **Create the topic**
   ```bash
   docker exec -it kafka /opt/kafka_2.12-2.3.0/bin/kafka-topics.sh --create --bootstrap-server kafka:9092 --replication-factor 1 --partitions 1 --topic coursesTopic
   ```
3. **Start MySQL** on the same network, as a container named `facultyDb` with a database called `coursesDb` (the consumer connects to `jdbc:mysql://facultyDb:3306/coursesDb`).
4. **Build and run the producer**
   ```bash
   cd Producer-Application
   docker image build -t adminimage .
   docker container run --network faculty-net --name admin -d -p 8080:8080 adminimage
   ```
5. **Build and run the consumer**
   ```bash
   cd Consumer-Application
   docker image build -t instructorimage .
   docker container run --network faculty-net --name instructor -d -p 8081:8081 instructorimage
   ```
6. **Try it in Postman:** send a `POST` with a course JSON to `http://localhost:8080/facultySystem/addCourse`, then `GET http://localhost:8081/facultySystem/list`.

The full command list is in [`Commands.txt`](Commands.txt).

## 👤 Author

**Emad Ali Emad** · [Portfolio](https://emadaliemad.github.io/EmadAliEmad/) · [LinkedIn](https://www.linkedin.com/in/emad-ali-emad-886647199/) · [GitHub](https://github.com/EmadAliEmad)
