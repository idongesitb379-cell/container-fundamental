Explanation of Dockerfile Instructions
Dockerrun-Executes commands during image building
FROM: Defines the Base Image. It is the foundation of the container. We used nginx:alpine because it is a lightweight, production-ready web server.
COPY: This instruction moves files from your the local machine into the container's file system. We used it to put our index.html where Nginx can find it.