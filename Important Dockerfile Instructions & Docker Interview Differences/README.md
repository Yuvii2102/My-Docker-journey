# Important Dockerfile Instructions & Docker Interview Differences

## Important Dockerfile Instructions

Dockerfile instructions are used to create Docker images. Each instruction performs a specific task during the image-building process or defines how the container should run.

| Instruction | Meaning |
|---|---|
| `FROM` | Specifies the base image. |
| `WORKDIR` | Sets the working directory inside the container. |
| `COPY` | Copies files and folders into the image. |
| `ADD` | Copies files and supports additional features like URL retrieval and archive extraction. |
| `RUN` | Executes commands during image building. |
| `CMD` | Specifies the default command to execute when a container starts. |
| `ENTRYPOINT` | Defines the main executable of a container. |
| `ENV` | Sets environment variables. |
| `ARG` | Defines variables that can be used during image building. |
| `EXPOSE` | Documents the port on which the container listens. |
| `USER` | Sets the user for subsequent instructions and container execution. |
| `VOLUME` | Defines a mount point for persistent data. |
| `LABEL` | Adds metadata to a Docker image. |

### Example Dockerfile

```dockerfile
FROM ubuntu:latest

WORKDIR /app

COPY . .

RUN apt-get update && apt-get install -y python3

ENV NAME=world

CMD ["python3", "app.py"]
```

### Explanation

- `FROM` – Uses Ubuntu as the base image.
- `WORKDIR` – Sets `/app` as the working directory.
- `COPY` – Copies application files into the container image.
- `RUN` – Updates package lists and installs Python 3.
- `ENV` – Sets an environment variable named `NAME` with the value `world`.
- `CMD` – Runs the Python application when the container starts.

---

## 11. Important Docker Interview Differences

These are some important Docker concepts that are commonly discussed in DevOps interviews.

| Concepts | Difference |
|---|---|
| Image vs Container | An image is a template used to create containers. A container is an instance of an image. |
| RUN vs CMD | `RUN` executes commands during image building, whereas `CMD` executes the default command when the container starts. |
| COPY vs ADD | `COPY` copies files into the image, whereas `ADD` supports additional features like archive extraction and URL retrieval. |
| CMD vs ENTRYPOINT | `CMD` provides default commands or arguments, whereas `ENTRYPOINT` defines the main executable of a container. |
| EXPOSE vs -p | `EXPOSE` documents a container port, whereas `-p` publishes the container port to the host. |
| Volume vs Bind Mount | A volume is managed by Docker, whereas a bind mount uses a specific path from the host machine. |
| Docker stop vs kill | `stop` gracefully stops a container, whereas `kill` immediately terminates it by default. |
| Docker exec vs attach | `exec` starts a new process inside a running container, whereas `attach` connects to the container's main process. |
| Docker pull vs push | `pull` downloads an image from a registry, whereas `push` uploads an image to a registry. |

### Quick Revision

- **Image vs Container:** Template vs Instance.
- **RUN vs CMD:** Build time vs Container start.
- **COPY vs ADD:** Normal copying vs Additional features.
- **CMD vs ENTRYPOINT:** Default command vs Main executable.
- **EXPOSE vs -p:** Documents port vs Publishes port.
- **Volume vs Bind Mount:** Docker-managed storage vs Host-path storage.
- **Stop vs Kill:** Graceful termination vs Immediate termination.
- **Exec vs Attach:** New process vs Existing main process.
- **Pull vs Push:** Download vs Upload.

---

## Conclusion

Understanding Dockerfile instructions and the differences between Docker concepts is important for working with Docker in real-world DevOps projects.

These concepts also help in answering practical and scenario-based Docker interview questions.
