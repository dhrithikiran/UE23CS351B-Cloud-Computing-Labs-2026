# Lab 4 – Docker Advanced: Networks, Volumes, and Microservices

## Objective

Learn how Docker containers communicate using networks, store persistent data using volumes, and simplify multi-container applications using Docker Compose. Build a simple two-user chat system that uses RabbitMQ for message passing.

---

## Date Started

3 February 2026

## Date Completed

3 February 2026

---

## Technologies, Tools, or Software Used

* Docker Desktop
* Docker Compose v5.0.1
* RabbitMQ
* Python
* Docker Networks
* Docker Volumes

---

## What I Implemented

* Verified Docker and Docker Compose installation
* Ran RabbitMQ inside a Docker container
* Learned about container isolation
* Created a custom Docker network
* Connected multiple containers using the same network
* Ran two chat clients (`user-a` and `user-b`)
* Used Docker Compose to manage all services
* Enabled Docker volumes to preserve chat history

---

## Steps I Followed

1. Verified Docker installation using `hello-world`.
2. Checked the Docker Compose version.
3. Created the project folder and copied the provided files.
4. Built the chat application image.
5. Started RabbitMQ manually.
6. Tried running the chat application and observed the networking issue.
7. Created a custom Docker network.
8. Connected RabbitMQ and both chat clients to the custom network.
9. Verified that the chat system worked.
10. Switched to Docker Compose for easier management.
11. Started RabbitMQ and both users using Docker Compose.
12. Verified communication between users.
13. Enabled Docker volumes.
14. Restarted the containers and confirmed that chat history was preserved.

---

## Project Structure

```text
docker-advanced-lab/
├── chat-app/
├── Dockerfile
├── docker-compose.yml
└── other supporting files
```

---

## Commands Used

```bash
# Verify Docker
docker run hello-world
docker compose version

# Build image
docker build -t chat-app .

# Manual setup
docker run -d --name rabbitmq rabbitmq:3-management
docker network create chat-net

docker run -d --name rabbitmq --network chat-net rabbitmq:3-management

docker run -it --name user-a --network chat-net \
-e RABBIT_HOST=rabbitmq \
-e QUEUE_NAME=queue_a \
-e TARGET_QUEUE=queue_b \
chat-app

docker run -it --name user-b --network chat-net \
-e RABBIT_HOST=rabbitmq \
-e QUEUE_NAME=queue_b \
-e TARGET_QUEUE=queue_a \
chat-app

# Cleanup
docker stop user-a user-b rabbitmq
docker rm user-a user-b rabbitmq
docker network rm chat-net

# Docker Compose
docker compose up rabbitmq
docker compose run --rm user-a
docker compose run --rm user-b

# Stop services
docker compose down
docker compose down -v
```

---

## Problems I Faced

* Containers could not communicate initially.
* Running multiple Docker commands manually was repetitive.
* Chat history was lost after restarting containers.

---

## How I Solved Them

* Created a custom Docker network for communication.
* Used Docker Compose to simplify container management.
* Enabled Docker volumes to store chat history permanently.

---

## Testing and Verification

* Used `docker ps` to check running containers.
* Sent messages between `user-a` and `user-b`.
* Restarted the containers and verified that old chat messages were still available.
* Captured the required screenshots for documentation.

---

## Results or Output

* Docker and Docker Compose were configured successfully.
* Two chat clients communicated through RabbitMQ.
* Docker Compose simplified the deployment process.
* Docker volumes preserved chat history after restarts.

---

## Key Learnings

* Docker containers are isolated by default.
* Custom Docker networks allow containers to communicate.
* Docker Compose simplifies multi-container applications.
* Docker volumes provide persistent storage.
* RabbitMQ enables message-based communication between services.

---

## Things to Remember for the Future

* Use Docker Compose for projects with multiple containers.
* Check Docker networking if containers cannot communicate.
* Use volumes whenever data persistence is required.
* Use `docker compose down -v` only when you want to remove stored data.
* Keep the `docker-compose.yml` file organized and readable.

---

## Possible Improvements

* Create a web interface for the chat application.
* Use a `.env` file for configuration.
* Add health checks for RabbitMQ.
* Explore advanced RabbitMQ routing methods.
* Improve the overall Docker Compose setup for larger applications.
