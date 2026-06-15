# Lab 6 – Jenkins and NGINX Load Balancing

## Objective

Learn how to automate application deployment using Jenkins, deploy multiple backend containers, and use NGINX as a load balancer to distribute traffic between them.

---

## Date Started

17 February 2026

## Date Completed

17 February 2026

---

## Technologies, Tools, or Software Used

* Jenkins
* Docker
* NGINX
* GitHub
* Groovy (Jenkins Pipeline)

---

## What I Implemented

* Set up Jenkins inside a Docker container
* Built a custom Jenkins image with Docker support
* Created a freestyle Jenkins job
* Added parameterized builds
* Created a Jenkins Pipeline
* Built and deployed backend Docker containers
* Deployed an NGINX load balancer
* Tested different load balancing strategies
* Connected Jenkins with GitHub using Poll SCM

---

## Steps I Followed

1. Created a GitHub repository and uploaded the project files.
2. Built and started a custom Jenkins Docker image.
3. Completed the Jenkins setup process.
4. Created a freestyle job to build the backend image.
5. Added a parameter to control the number of backend containers.
6. Modified the build script to deploy one or two backend containers.
7. Created a Pipeline job using a Jenkinsfile.
8. Added stages for cloning, building, deploying backends, and deploying NGINX.
9. Added delay commands to avoid startup issues.
10. Executed the pipeline successfully.
11. Tested Round-Robin load balancing.
12. Tested Least Connections load balancing.
13. Tested IP Hash load balancing.
14. Pushed configuration changes to GitHub and reran the pipeline.

---

## Project Structure

```text id="r7xv8f"
CC_Lab-6/
├── backend/
│   ├── app.py
│   └── Dockerfile
├── nginx/
│   └── default.conf
├── docker-compose.yml
├── Jenkinsfile
├── Dockerfile.jenkins
└── README.md
```

---

## Commands Used

```bash id="x6pcz1"
# Jenkins setup
docker pull jenkins/jenkins:lts

docker build -t jenkins-docker -f Dockerfile.jenkins .

docker run -d \
-p 8080:8080 \
-p 50000:50000 \
-v jenkins_home:/var/jenkins_home \
-v /var/run/docker.sock:/var/run/docker.sock \
--name jenkins \
jenkins-docker

# Get admin password
docker exec jenkins \
cat /var/jenkins_home/secrets/initialAdminPassword

# Build backend
cd CC_Lab-6
docker build -t backend-app backend/

# Run backend containers
docker run -d --name backend1 backend-app
docker run -d --name backend2 backend-app

# Run NGINX
docker run -d \
--name nginx-lb \
-p 9090:80 \
-v $(pwd)/nginx/default.conf:/etc/nginx/conf.d/default.conf \
nginx

# Check containers
docker ps

# Git commands
git init
git checkout -b main
git remote add origin <repository-url>
git add .
git commit -m "Initial Jenkins lab setup"
git push -u origin main
```

---

## Problems I Faced

* Jenkins could not access Docker.
* NGINX started before backend containers were ready.
* Received a 504 Bad Gateway error during testing.

---

## How I Solved Them

* Ran the Jenkins container with the required Docker permissions.
* Added delay (`sleep`) commands in the pipeline.
* Verified container status and logs to troubleshoot the 504 error.
* Documented the unresolved issue and understood its possible causes.

---

## Testing and Verification

* Checked Jenkins console output for successful builds.
* Verified backend containers using `docker ps`.
* Monitored the Jenkins Pipeline Stage View.
* Tested load balancing by refreshing the browser multiple times.
* Checked NGINX logs after configuration changes.

---

## Results or Output

* Jenkins was successfully configured.
* Backend Docker image was built automatically.
* Parameterized builds deployed different numbers of backend containers.
* Jenkins Pipeline automated the deployment process.
* NGINX distributed traffic between backend services.
* Pipeline stages completed successfully.
* Load balancing concepts were demonstrated, although a 504 error was observed during final testing.

---

## Key Learnings

* Jenkins can automate Docker-based deployments.
* Freestyle jobs are simple, while Pipelines are easier to maintain.
* Parameterized builds increase flexibility.
* NGINX supports multiple load balancing strategies.
* Pipeline stages simplify debugging.
* Container startup timing can affect deployment success.
* A 504 Bad Gateway error usually indicates communication problems between the load balancer and backend services.

---

## Things to Remember for the Future

* Ensure Jenkins has permission to run Docker commands.
* Verify project paths used in the Jenkinsfile.
* Poll SCM does not trigger immediately; use manual builds for quick testing.
* Keep NGINX and backend containers on the same network.
* Add startup delays or health checks for dependent services.

---

## Possible Improvements

* Use Docker Compose to manage all services.
* Replace sleep commands with proper health checks.
* Explore reverse proxies like Traefik.
* Use multibranch Jenkins pipelines.
* Run Jenkins with a more secure non-root configuration.
