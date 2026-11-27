# My Docker Zero to Hero Documentation – Hands-on Practicals I Learned and Practiced

This repository contains my hands-on Docker learning journey. I have practised Docker commands, created containers and custom images, worked with volumes, networking, Docker Hub and Docker Compose.

---

## PHASE 1: Check Docker Installation

First, I installed Docker on my Ubuntu EC2 instance and checked whether it was working properly.

**Commands:**

```bash
sudo apt update
sudo apt install docker.io
docker --version
docker info
sudo usermod -aG docker ubuntu
docker system df
```

---

## PHASE 2: Download Docker Images

Docker images are used to create containers. I downloaded the Ubuntu image from Docker Hub.

**Commands:**

```bash
docker pull ubuntu:latest
docker images
docker image inspect ubuntu
```

---

## PHASE 3: Create My First Container

I created my first Ubuntu container and opened its terminal.

**Command:**

```bash
docker run -it ubuntu bash
```

Inside the container, I executed these commands:

```bash
pwd
ls
whoami
exit
```

To check the containers:

```bash
docker ps
docker ps -a
```

- `docker ps` – Shows running containers.
- `docker ps -a` – Shows all containers, including stopped ones.

---

## PHASE 4: Understanding Containers and Docker Commands

While practising, I encountered this error:

```text
ash: docker: command not found
```

**Why did this happen?**

I had executed:

```bash
docker run -it ubuntu bash
```

This opened an Ubuntu container terminal.

My prompt changed from:

```text
ubuntu@ip-172-31-19-110:~/docker-project$
```

To:

```text
root@3af80ccd5ebe:/#
```

This means I was inside the container.

Docker commands were available on my EC2 host, not inside that container.

### Step 1: Exit the container

```bash
exit
```

### Step 2: Run Nginx from the EC2 terminal

```bash
docker run -d -p 8080:80 nginx
```

### Step 3: Check running containers

```bash
docker ps
```

### Step 4: Access Nginx

Open this URL in your browser:

```text
http://YOUR-EC2-PUBLIC-IP:8080
```

I successfully accessed the Nginx welcome page.

### Create a custom container name

```bash
docker run --name test-container ubuntu
```

Check all containers:

```bash
docker ps -a
```

I used a custom name instead of the automatically generated container name.

Another way to rename an existing container:

```bash
docker rename old_name new_name
docker rename gallant_vaughan yuvraj
```

---

## PHASE 5: Manage Containers

I practised different commands to manage Docker containers.

| Task | Command |
|---|---|
| Check running containers | `docker ps` |
| Check all containers | `docker ps -a` |
| Start a container | `docker start yuvraj` |
| Stop a container | `docker stop mycontainer` |
| Start a stopped container | `docker start mycontainer` |
| Restart a container | `docker restart mycontainer` |
| Remove a container | `docker rm mycontainer` |
| Forcefully remove a container | `docker rm -f mycontainer` |
| Pause a container | `docker pause mycontainer` |
| Resume a container | `docker unpause mycontainer` |

---

## PHASE 6: Create My Own Docker Image

**Real-life scenario:**

Imagine you have a Python application. Instead of installing Python and configuring everything manually on every server, you can create a Docker image containing your application and its requirements.

### Step 1: Create a project directory

```bash
mkdir docker-project
cd docker-project
```

### Step 2: Create the Python application

```bash
vim app.py
```

**Python code:**

```python
import os

name = os.getenv("NAME", "world")

print("Hello", name)
```

Here, the application reads the environment variable `NAME`. If no value is provided, it uses `world`.

### Step 3: Create the Dockerfile

```bash
vim Dockerfile
```

**Dockerfile:**

```dockerfile
FROM ubuntu:latest

WORKDIR /app

COPY . .

RUN apt-get update && apt-get install -y python3

ENV NAME=world

CMD ["python3", "app.py"]
```

**Dockerfile explanation:**

- `FROM` – Uses Ubuntu as the base image.
- `WORKDIR` – Sets the working directory inside the container.
- `COPY` – Copies application files into the container.
- `RUN` – Installs Python3.
- `ENV` – Sets the environment variable.
- `CMD` – Runs the Python application when the container starts.

### Step 4: Build the Docker image

```bash
docker build -t myapp:v1 .
```

This builds my custom Docker image.

Check the images:

```bash
docker images
```

Now you can see `myapp:v1`.

### Step 5: Run the application

```bash
docker run myapp:v1
```

**Output:**

```text
Hello world
```

### Step 6: Run with a custom name

```bash
docker run --name mycontainer myapp:v1
```

### Step 7: Run in the background

```bash
docker run -d --name mycontainer myapp:v1
```

Check the containers:

```bash
docker ps -a
```

---

## PHASE 7: Troubleshoot Docker Containers

**Real-life scenario:**

Imagine your application is running inside a Docker container, but it is not responding.

As a DevOps Engineer, you need to investigate the issue.

### Step 1: Create a container for practice

```bash
docker run --name mycontainer2 ubuntu
```

Another way to create an interactive container:

```bash
docker run -it --name mycontainer2 ubuntu bash
```

### Step 2: Start an existing container

```bash
docker start -ai mycontainer2
```

Or:

```bash
docker start mycontainer2
```

### Step 3: Check container logs

```bash
docker logs mycontainer2
```

This displays the output generated by the container.

### Step 4: Practise troubleshooting commands

```bash
docker ps -a
docker start ubuntu-test
docker exec -it ubuntu-test bash
docker logs ubuntu-test
docker exec ubuntu-test ls
docker top ubuntu-test
docker stats
docker inspect ubuntu-test
```

**Important differences:**

| Command | Purpose |
|---|---|
| `docker start` | Starts a stopped container. |
| `docker start -ai` | Starts and attaches to its interactive terminal. |
| `docker exec -it` | Opens a new terminal inside a running container. |
| `docker logs` | Displays container logs. |

**Remember:**

- `docker run -it` creates a container and opens an interactive terminal.
- `docker exec -it` opens another terminal inside an already running container.
- `docker start` starts an existing stopped container.

### Real-life interview scenario

**Interviewer:** Your application is running inside a Docker container, but it is not responding. What will you do?

**Answer:**

1. Check `docker ps`.
2. Check `docker logs`.
3. Enter using `docker exec`.
4. Check application processes.
5. Verify port mapping and network connectivity.

**Remember where to run commands:**

| Task | Where to run |
|---|---|
| Enter container | Host |
| View logs | Host |
| List containers | Host |
| Linux commands like `ls`, `pwd`, `mkdir` | Container |

---

## PHASE 8: Docker Port Mapping

**Real-life scenario:**

Imagine your application runs on port 80 inside a container.

But users need to access it through your server's port 8081.

Docker port mapping helps us connect the host port to the container port.

### Step 1: Run Nginx with port mapping

```bash
docker run -d --name web -p 8081:80 nginx
```

Here:

- `8081` – Host port.
- `80` – Container port.

### Step 2: Check running containers

```bash
docker ps
```

### Step 3: Access Nginx

```text
http://YOUR-EC2-PUBLIC-IP:8081
```

My EC2 URL:

```text
http://54.242.91.110:8081
```

### Step 4: Check port mapping

```bash
docker port web
```

---

## PHASE 9: Docker Volumes

**Real-life scenario:**

Imagine your application stores important data inside a Docker container.

If the container is deleted, you don't want to lose that data.

That's why we use Docker Volumes.

Docker volumes store data separately from containers. Even if a container is deleted, the data remains in the volume.

### Step 1: List existing volumes

```bash
docker volume ls
```

This lists all Docker volumes.

### Step 2: Create a volume

```bash
docker volume create myvolume
```

This creates a volume named `myvolume`.

### Step 3: Inspect the volume

```bash
docker volume inspect myvolume
```

This displays details about the volume, including its mountpoint.

### Step 4: Create a container and attach the volume

```bash
docker run -d \
  --name mycontainer \
  -v myvolume:/app/data \
  ubuntu sleep infinity
```

**Explanation:**

- `-d` – Runs the container in the background.
- `--name` – Assigns a name to the container.
- `-v myvolume:/app/data` – Mounts the volume inside the container.
- `ubuntu` – Uses the Ubuntu image.
- `sleep infinity` – Keeps the container running.

### Step 5: Enter the container

```bash
docker exec -it mycontainer bash
```

Now you are inside the Ubuntu container.

### Step 6: Create a file inside the volume

```bash
echo "Important Data" > /app/data/file.txt
```

Check the file:

```bash
cat /app/data/file.txt
```

**Output:**

```text
Important Data
```

### Step 7: Exit the container

```bash
exit
```

### Step 8: Remove the first container

Run this on your EC2 host terminal:

```bash
docker rm -f mycontainer
```

This removes the container but does not delete the volume.

### Step 9: Create another container using the same volume

First, remove the old `newcontainer` if it exists:

```bash
docker rm -f newcontainer
```

Now create a new container:

```bash
docker run -it \
  --name newcontainer \
  -v myvolume:/app/data \
  ubuntu bash
```

### Step 10: Check whether the data still exists

Inside the new container:

```bash
cat /app/data/file.txt
```

**Expected output:**

```text
Important Data
```

Success! Your data is still available.

### Understanding what happened

**First container: `mycontainer`**

- Created `file.txt`.
- Stored data in the volume.

**Docker volume: `myvolume`**

- Stores important data.
- Provides persistent storage.
- Can be reused by another container.

**Second container: `newcontainer`**

- Uses the same volume.
- Reads the existing `file.txt`.

### Important Docker Volume commands

| Command | Purpose |
|---|---|
| `docker volume ls` | Lists volumes. |
| `docker volume create` | Creates a volume. |
| `docker volume inspect` | Inspects a volume. |
| `docker volume rm` | Removes a volume. |
| `docker volume prune` | Removes unused volumes. |
| `docker volume ls -q` | Lists volume IDs/names. |

**Important:** Don't run `docker volume rm myvolume` or `docker volume prune` during this practice. They can delete your stored data.

### Interview question

**Q: What is a Docker Volume and why do we use it?**

**Answer:**

A Docker volume is used to store data outside the container. If a container is deleted or recreated, the data remains safe in the volume. We use volumes for persistent data storage.

**Remember:**

- Container = Application environment.
- Volume = Persistent data storage.

Even if you delete the container, your data stays safe in the volume.

---

## PHASE 10: Docker Networking

**Real-life scenario:**

Imagine your company has two containers:

- Frontend: Handles the user interface.
- Backend: Handles application logic.

Both containers need to communicate with each other.

We use Docker Networks to allow containers to communicate.

### Step 1: List networks

```bash
docker network ls
```

Lists all available Docker networks.

Docker provides three default networks:

- bridge
- host
- none

### Step 2: Create a network

```bash
docker network create mynetwork
```

Creates a custom Docker network named `mynetwork`.

### Step 3: Inspect the network

```bash
docker network inspect mynetwork
```

Displays network details, including connected containers and their IP addresses.

### Step 4: Create a backend container

```bash
docker run -d \
  --name backend \
  --network mynetwork \
  nginx
```

Creates an Nginx container named `backend` and connects it to `mynetwork`.

### Step 5: Create a frontend container

```bash
docker run -d \
  --name frontend \
  --network mynetwork \
  nginx
```

Creates another Nginx container named `frontend` in the same network.

### Step 6: Check running containers

```bash
docker ps
```

Checks whether both frontend and backend containers are running.

### Step 7: Test communication between containers

Enter the frontend container:

```bash
docker exec -it frontend bash
```

Inside the frontend container, run:

```bash
curl http://backend
```

This sends a request from the frontend container to the backend container using its name.

**Expected output:** Nginx welcome page HTML.

If curl is not installed, install it:

```bash
apt update
apt install curl -y
```

Exit the container:

```bash
exit
```

### Step 8: Connect an existing container

```bash
docker start ubuntu-test
```

Connect the existing container to the network:

```bash
docker network connect mynetwork ubuntu-test
```

This connects an already existing container to `mynetwork`.

### Step 9: Disconnect a container

```bash
docker network disconnect mynetwork ubuntu-test
```

Disconnects the container from `mynetwork`.

### Step 10: Inspect the network

```bash
docker network inspect mynetwork
```

Checks which containers are currently connected to `mynetwork`.

### Step 11: Remove containers

```bash
docker rm -f frontend backend
```

Removes the frontend and backend containers.

### Step 12: Remove the network

```bash
docker network rm mynetwork
```

Removes the custom Docker network.

### Important Docker Networking commands

| Command | Purpose |
|---|---|
| `docker network ls` | Lists networks. |
| `docker network create` | Creates a network. |
| `docker network inspect` | Inspects a network. |
| `docker network connect` | Connects a container. |
| `docker network disconnect` | Disconnects a container. |
| `docker network rm` | Removes a network. |

### Important interview questions

**Q1. What is Docker Networking?**

Docker Networking allows containers to communicate with each other and with external networks.

**Q2. How do two containers communicate with each other?**

Containers connected to the same user-defined bridge network can communicate using their container names.

**Q3. What is a user-defined bridge network?**

It is a custom Docker network that allows containers to communicate with each other using Docker's built-in DNS.

**Q4. Why do we use Docker Networking?**

We use it to connect different application components like frontend, backend and database containers.

### What I learned practically

1. Listed existing Docker networks.
2. Created a custom network called `mynetwork`.
3. Created frontend and backend containers.
4. Connected both containers to the same network.
5. Tested communication using `curl http://backend`.
6. Connected and disconnected an existing container.
7. Inspected and removed the network.

**Phase 10 completed!**

The most important concept to remember:

Frontend + Backend + Database can run in separate containers and communicate through a Docker network.

---

## PHASE 11: Docker Hub

**Real-life scenario:**

You've successfully built your application image.

Now your company wants to store it in Docker Hub so another server can download it.

### Step 1: Login to Docker Hub

```bash
docker login
```

### Step 2: Check existing images

```bash
docker images
```

My Docker image is `myapp:v1` and my Docker Hub username is `yuvi2102`.

### Step 3: Tag your image

```bash
docker tag myapp:v1 yuvi2102/myapp:v1
```

This gives my image a Docker Hub repository name.

### Step 4: Verify the tagged image

```bash
docker images
```

You should see:

```text
myapp:v1
yuvi2102/myapp:v1
```

### Step 5: Push the image to Docker Hub

```bash
docker push yuvi2102/myapp:v1
```

This uploads my Docker image to Docker Hub.

### Step 6: Pull the image on another server

```bash
docker pull yuvi2102/myapp:v1
```

### Step 7: Run the application

```bash
docker run yuvi2102/myapp:v1
```

That's how we share Docker images between different environments.

---

## PHASE 12: Docker Compose

**Real-life scenario:**

Imagine your company has a MERN application.

It contains three services:

- Frontend: React application.
- Backend: Node.js application.
- Database: MongoDB.

Instead of starting all three containers manually, we use Docker Compose to manage them together.

### Step 1: Install Docker Compose

```bash
sudo apt install docker-compose-plugin -y
```

### Step 2: Check Docker Compose version

```bash
docker compose version
```

This checks whether Docker Compose is installed and available.

**Expected output:**

```text
Docker Compose version v2.x.x
```

### Important Docker Compose commands

**1. Start all services**

```bash
docker compose up
```

Starts all services defined in the `compose.yaml` or `docker-compose.yml` file.

**2. Start services in the background**

```bash
docker compose up -d
```

Runs all services in detached mode.

**3. List services**

```bash
docker compose ps
```

Displays the status of services.

**4. Display logs**

```bash
docker compose logs
```

Displays logs from all services.

**5. Follow live logs**

```bash
docker compose logs -f
```

Displays logs continuously.

**6. Enter the backend container**

```bash
docker compose exec backend bash
```

Opens a terminal inside the backend container.

**7. Restart services**

```bash
docker compose restart
```

Restarts all services.

**8. Stop and remove services**

```bash
docker compose down
```

Stops and removes the containers and networks created by Docker Compose.

---

## PHASE 13: Docker Cleanup

**Real-life scenario:**

Finally, imagine your server has accumulated unused Docker resources.

As a DevOps Engineer, you need to clean them up.

### 1. Remove stopped containers

```bash
docker container prune
```

### 2. Remove unused images

```bash
docker image prune
```

### 3. Remove unused volumes

```bash
docker volume prune
```

### 4. Remove unused networks

```bash
docker network prune
```

### 5. Remove unused Docker resources

```bash
docker system prune
```

### 6. Check disk usage

```bash
docker system df
```

**Important:** Be careful with cleanup commands, especially `docker volume prune`, because unused volumes may contain data you still need.

---

## My Docker Learning Summary

Through these practicals, I learned how to:

1. Install Docker on an Ubuntu EC2 instance.
2. Download and inspect Docker images.
3. Create and manage containers.
4. Build my own Docker image using a Dockerfile.
5. Run applications inside containers.
6. Understand the difference between Docker host and container terminals.
7. Troubleshoot containers using logs and other commands.
8. Expose applications using port mapping.
9. Store persistent data using Docker Volumes.
10. Connect containers using Docker Networking.
11. Push and pull images using Docker Hub.
12. Manage multiple services using Docker Compose.
13. Clean up unused Docker resources.

**My main takeaway:**

Docker helps us package applications and their dependencies into containers. It makes applications easier to build, run, share and deploy across different environments.

This is my hands-on Docker learning journey as part of my Cloud and DevOps preparation.
