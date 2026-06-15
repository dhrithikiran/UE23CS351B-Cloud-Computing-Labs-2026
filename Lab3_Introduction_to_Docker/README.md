# Lab 3 – Introduction to Docker

## Objective

Learn the basics of Docker: images, containers, Dockerfiles, and Docker Hub. Package a machine learning web application (spam classifier) into a container and run it anywhere.

---

## Date Started

January 2026

## Date Completed

January 2026

---

## Technologies, Tools, or Software Used

* Docker Desktop (macOS / Ubuntu WSL)
* Python 3.10
* Flask
* scikit-learn
* HTML / CSS
* Docker Hub

---

## What I Implemented

* Verified Docker installation using `hello-world`
* Pulled a Python base image from Docker Hub
* Wrote a Dockerfile for a spam classifier web application
* Built a custom Docker image
* Ran the container and accessed the web interface
* Added my SRN and simple CSS styling to the HTML page
* Pushed the image to Docker Hub
* Removed local containers and images
* Pulled the image back from Docker Hub for verification

---

## Steps I Followed

1. Created a folder with my SRN.
2. Verified Docker installation using `docker run hello-world`.
3. Checked available containers and images.
4. Pulled the `python:3.10-slim` image.
5. Added the provided application files.
6. Modified `index.html` by adding my SRN and styling.
7. Created a Dockerfile.
8. Built the Docker image.
9. Ran the container with port mapping.
10. Opened the application in a browser.
11. Logged into Docker Hub.
12. Tagged the Docker image.
13. Pushed the image to Docker Hub.
14. Verified the repository online.
15. Stopped and removed the running container.
16. Deleted local Docker images.
17. Pulled the image again from Docker Hub to confirm everything worked.

---

## Project Structure

```text
ml-docker-PES1UG23AM099/
├── app.py
├── spam_classifier_model.pkl
├── tfidf_vectorizer.pkl
├── templates/
│   └── index.html
└── Dockerfile
```

---

## Commands Used

```bash
# Verify Docker
docker run hello-world

# View containers and images
docker ps
docker ps -a
docker images

# Pull Python image
docker pull python:3.10-slim

# Build Docker image
docker build -t spam-web-app-pes1ug23am099 .

# Run container
docker run -d -p 5050:5000 spam-web-app-pes1ug23am099

# Docker Hub
docker login
docker tag spam-web-app-pes1ug23am099 dhrithikiran/spam-web-app-pes1ug23am099:v1
docker push dhrithikiran/spam-web-app-pes1ug23am099:v1

# Stop and remove container
docker stop <container_id>
docker rm <container_id>

# Remove images
docker rmi spam-web-app-pes1ug23am099
docker rmi dhrithikiran/spam-web-app-pes1ug23am099:v1

# Pull image again
docker pull dhrithikiran/spam-web-app-pes1ug23am099:v1
```

---

## Problems I Faced

* Port 5000 was already in use.
* Installing scikit-learn increased build time.
* Docker displayed a root user warning.

---

## How I Solved Them

* Used port `5050` instead of `5000`.
* Waited for the initial build process to complete.
* Ignored the development warning since it was expected.

---

## Testing and Verification

* Verified the container using `docker ps`.
* Opened `http://localhost:5050` and confirmed the application was running.
* Checked Docker Hub for the uploaded repository.
* Pulled the image after deleting local copies to ensure it was correctly stored online.

---

## Results or Output

* Docker installed successfully.
* Custom Docker image built.
* Spam classifier application ran inside a container.
* Docker image uploaded to Docker Hub.
* Successfully re-downloaded and executed the image.

---

## Key Learnings

* Docker images act as templates for containers.
* Containers provide isolated environments.
* Dockerfiles automate application packaging.
* Port mapping connects container services to the host machine.
* Docker Hub can be used to share and store images.

---

## Things to Remember for the Future

* Run Docker commands from the project directory.
* Use `docker ps -a` to view stopped containers.
* Use the format `username/repository:tag` when pushing to Docker Hub.
* Check for port conflicts before starting a container.
* Use `docker rmi -f` if an image cannot be removed normally.

---

## Possible Improvements

* Add a `.dockerignore` file.
* Reduce image size using multi-stage builds.
* Use environment variables for configuration.
* Explore Docker Compose for multi-container applications.
* Improve Dockerfile optimization for faster builds.
