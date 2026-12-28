
GIT AND DOCKER PRACTICAL CHEAT SHEET

Note: Replace the example names with your own names. Use the same names consistently in every command.

GIT COMMANDS

1. Create a repository

mkdir project_name
cd project_name
git init
git status

Example:
mkdir collegeproject
cd collegeproject
git init

2. Add and commit files

git add filename
git add .
git commit -m "message"

Example:
echo "Hello Git" > index.html
git add index.html
git commit -m "First commit"

3. Check changes and history

git status
git diff
git diff --staged
git log
git log --oneline

4. Branching and merging

git branch
git switch -c branch_name
git switch branch_name
git merge branch_name
git branch -d branch_name

Example:
git switch -c feature
git add .
git commit -m "Added feature"
git switch main
git merge feature

5. Resolve merge conflicts

git merge feature
Edit the conflicted file and resolve the changes.
git add .
git commit -m "Resolved merge conflict"

6. GitHub remote commands

git remote -v
git remote add origin URL
git push -u origin main
git push
git pull origin main
git fetch
git clone URL

Example:
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main

Replace USERNAME with your GitHub username and REPOSITORY with your repository name.

DOCKER COMMANDS

1. Check Docker installation

docker --version
docker info
docker help

2. Docker images

docker pull image_name
docker images
docker rmi image_name

Example:
docker pull nginx
docker images

Replace image_name with the image you want, such as nginx.

3. Create and manage containers

docker run image_name
docker run -d --name container_name image_name
docker ps
docker ps -a
docker stop container_name
docker start container_name
docker restart container_name
docker rm container_name
docker logs container_name
docker inspect container_name
docker exec -it container_name sh

Example:
docker pull nginx
docker run -d --name mycontainer nginx
docker ps
docker stop mycontainer
docker start mycontainer

Replace container_name with the name you choose for your container and image_name with the image you want to use.

4. Test Docker

docker run hello-world

Purpose: Checks whether Docker is working correctly.

5. Copy files between host and container

Host to container:
docker cp index.html mycontainer:/usr/share/nginx/html/index.html

Container to host:
docker cp mycontainer:/usr/share/nginx/html/index.html .

Replace index.html with your file name and mycontainer with your container name.

6. Port mapping

Syntax:
docker run -d -p HOST_PORT:CONTAINER_PORT --name CONTAINER_NAME IMAGE_NAME

Example:
docker run -d -p 8080:80 --name website nginx

HOST_PORT = Port on your computer.
CONTAINER_PORT = Port inside the container.
CONTAINER_NAME = Name you choose for the container.
IMAGE_NAME = Image used to create the container.

Open http://localhost:8080 in your browser.

DOCKERFILE AND CUSTOM IMAGE

1. Create a project folder

mkdir mywebsite
cd mywebsite

Create two files inside the folder:
index.html
Dockerfile

2. Example index.html

<h1>Hello from Docker!</h1>

3. Example Dockerfile

FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

4. Dockerfile instructions

FROM = Selects the base image.
WORKDIR = Sets the working directory.
COPY = Copies files into the image.
ADD = Adds files or archives.
RUN = Executes commands during image building.
EXPOSE = Documents the container port.
CMD = Sets the default command.
ENTRYPOINT = Sets the main executable.
ENV = Sets environment variables.

5. Build a custom image

docker build -t IMAGE_NAME .

Example:
docker build -t mywebsite .

IMAGE_NAME = Your custom image name.
. = Current folder containing the Dockerfile.

6. Run the custom container

docker run -d -p 8080:80 --name website-container mywebsite

website-container = Container name.
mywebsite = Image name.
8080:80 = Host port and container port.

Open http://localhost:8080 to view the website.

DOCKER NETWORKING

1. Create a network

docker network create NETWORK_NAME

Example:
docker network create mynetwork

2. List networks

docker network ls

3. Inspect a network

docker network inspect mynetwork

4. Create a container inside a network

docker run -dit --name container1 --network mynetwork nginx

container1 = Container name.
mynetwork = Network name.
nginx = Image name.

5. Connect an existing container to a network

docker network connect mynetwork container2

mynetwork = Network name.
container2 = Existing container name.

6. Disconnect a container from a network

docker network disconnect mynetwork container2

7. Remove a network

docker network rm mynetwork

8. Remove unused networks

docker network prune

DOCKER COMPOSE

1. Create a file named compose.yaml

services:
  web:
    image: nginx
    container_name: myweb
    ports:
      - "8080:80"

web = Service name.
nginx = Image name.
myweb = Container name.
8080:80 = Port mapping.

2. Docker Compose commands

docker compose up -d
docker compose down
docker compose ps
docker compose logs

up -d = Starts services in the background.
down = Stops and removes Compose services.
ps = Lists Compose containers.
logs = Displays service logs.

DOCKER SWARM

docker swarm init
docker node ls
docker service create --name web nginx
docker service ls
docker service scale web=3
docker service rm web
docker stack deploy -c compose.yaml mystack
docker swarm leave --force

web = Service name.
nginx = Image name.
3 = Number of replicas.
mystack = Stack name.

BASIC KUBERNETES COMMANDS

kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl create deployment myapp --image=nginx
kubectl expose deployment myapp --type=NodePort --port=80
kubectl delete deployment myapp

myapp = Deployment name.
nginx = Image name.
80 = Container service port.

IMPORTANT DIFFERENCES

git add = Stages changes.
git commit = Saves staged changes.
git fetch = Downloads remote updates.
git pull = Downloads and integrates remote updates.
git push = Uploads local commits.
git clone = Copies a remote repository.

docker images = Lists images.
docker ps = Lists running containers.
docker ps -a = Lists all containers.
docker stop = Stops a container.
docker rm = Removes a container.
docker rmi = Removes an image.
docker run = Creates and starts a container.
docker start = Starts an existing stopped container.
EXPOSE = Documents a container port.
-p = Publishes a container port to the host.

TROUBLESHOOTING

Docker daemon not running = Start Docker Desktop.
Container name already exists = Remove or rename the existing container.
Image not found = Run docker pull IMAGE_NAME.
Dockerfile not found = Check that the file is named exactly Dockerfile.
Port already allocated = Choose another host port.
Cannot remove a network = Disconnect containers first.
Cannot remove a running container = Stop it first.
Git merge conflict = Edit the file, run git add, then git commit.

FINAL REMINDERS

1. Run Docker commands with Docker Desktop running.
2. Run Git commands inside the correct repository folder.
3. Docker port mapping format is HOST_PORT:CONTAINER_PORT.
4. Dockerfile must be named exactly Dockerfile, without .txt.
5. The dot at the end of docker build -t mywebsite . represents the current directory.
6. Use consistent names for containers, images, networks and branches.
