### 1. **What is the base image used in the Dockerfile?**

To find out the base image in a Dockerfile, inspect the `FROM` statement at the beginning of the file.

```bash
cat Dockerfile
```

The `FROM` statement specifies the base image being used.

---

### 2. **What command is used to run the application inside the container?**

The command used to run the application in a container is defined in the `CMD` or `ENTRYPOINT` section of the Dockerfile.

To inspect it:

```bash
cat Dockerfile
```

Look for the `CMD` or `ENTRYPOINT` instruction, which specifies how the application is launched.

---

### 3. **Build a Docker image using the Dockerfile and name it `webapp-color`.**

To build the Docker image from the Dockerfile, run the following command:

```bash
docker build -t webapp-color .
```

This command builds an image and names it `webapp-color` without specifying any tag, so it defaults to the `latest` tag.

---

### 4. **Run an instance of the image `webapp-color` and publish port 8080 on the container to 8282 on the host.**

To run the container, mapping the container's port 8080 to the host's port 8282:

```bash
docker run -d -p 8282:8080 webapp-color
```

This command runs the container in detached mode (`-d`), maps the container's port 8080 to host port 8282, and starts an instance of `webapp-color`.

---

### 5. **What is the base Operating System used by the `python:3.6` image?**

To find the base operating system of the `python:3.6` image, you can run a container interactively and check the OS details:

```bash
docker run -it python:3.6 /bin/bash
```

Inside the container, use the following command to check the operating system:

```bash
cat /etc/os-release
```

This will provide information about the base OS of the `python:3.6` image.

---

### 6. **Why use `-it` in the command `docker run -it python:3.6 /bin/bash`?**

The `-it` option in Docker is used to run a container interactively with a pseudo-TTY. Here's the breakdown:
- `-i` keeps STDIN open to interact with the container.
- `-t` allocates a pseudo-terminal.

The full command:

```bash
docker run -it python:3.6 /bin/bash
```

Allows you to interact with the container's shell directly.

---

### 7. **Build a smaller Docker image using the same Dockerfile and name it `webapp-color:lite`.**

To build a smaller image, modify the base image in the Dockerfile to something smaller like `python:3.6-alpine` and ensure that the final image size is under 150MB.

Here’s how you would build it:

```bash
docker build -t webapp-color:lite .
```

By changing the base image to `python:3.6-alpine`, you reduce the size of the final image.


# Docker compose

Docker compose make executing docker run easier.

### Short Summary:
- **`docker compose up --build`**: Rebuild images and start the services.
- **`docker compose up`**: Start services using already built images (or build if necessary).
- **`docker compose down`**: Stop and remove all services, networks, and containers created by the `docker-compose` command.

This command starts the services defined in the `docker-compose.yml` file.



### 1. **`docker compose up --build`**

This command does two things:
- **`up`**: creates and starts the services defined in the `docker-compose.yml` file.
- **`--build`**: Forces the recreation (rebuild) of the images, even if the images already exist locally.

#### What it does:
- When you run `docker compose up --build`, Docker Compose will:
  1. Build or rebuild any images defined in the `docker-compose.yml` file.
  2. Create and start the containers for each service.
  3. If there are changes in your Dockerfile or the dependencies, it will rebuild the images before launching the containers.
  
#### When to use:
- Use this when you’ve made changes to the Dockerfile or dependencies and want to ensure those changes are reflected in the container.

---

### 2. **`docker compose up`**

**`docker compose up`** essentially does three things for each service defined in your `docker-compose.yml` file:

#### 1. **Create** the services:
   - If the containers do not already exist, Docker Compose will **create** new containers from the images specified in the `docker-compose.yml` file. If an image doesn’t exist locally, it will either pull it from a registry (like Docker Hub) or build it (if you have a build context defined).

#### 2. **Start** the services:
   - If the containers already exist but are stopped, Docker Compose will **start** them. This means it will resume the containers without recreating them. If they don’t exist, it will create and then start the containers.

#### 3. **Run** the services:
   - Once the services are started, the containers will begin to **run** the applications or processes they are configured for. For example, a web server, a database, or any other program defined in the Dockerfile or `docker-compose.yml` will start running.


### Summary:
When you run `docker compose up`, Docker:
1. **Create** the containers (if they don’t already exist).
2. **Start** the containers (if they exist but are stopped).
3. **Run** The actual processes inside the containers (like a web server, database, etc.) are executed and kept running.

If the containers are already running, it just continues to run them.

#### What it does:
- When you run `docker compose up` (without `--build`), Docker Compose will:
  1. Look for any pre-built images for your services.
  2. If the images are already built, it will use those to create and start the containers.
  3. If the images don’t exist, it will automatically build them (but only if they haven't been built before).
  
#### When to use:
- Use this when you want to start your application without forcing a rebuild of the images.
- It is faster than `docker compose up --build` because it doesn’t rebuild the images unless necessary.

---
### 3.  **`docker compose up -d`**

The `-d` flag stands for **detached mode**.

#### What it does:
- When you run `docker compose up -d`, Docker Compose will:
  1. Create and start all services defined in the `docker-compose.yml` file, just like the regular `docker compose up` command.
  2. Run the containers in **detached mode**, meaning they will run in the background.

#### Key differences:
- Without `-d`, the logs of the running containers are attached to your terminal, and you can see the output of the containers live. The terminal will be occupied until you stop the services with `Ctrl + C`.
- With `-d`, the containers will start in the background, and the terminal is freed up immediately, allowing you to continue using it.
  

#### How to view running services:
After running `docker compose up -d`, you can view the running containers with:
```bash
docker ps
```

If you want to see the logs of the containers while they run in detached mode, you can use:
```bash
docker compose logs
```

#### When to use:
- Use this when you want to run your services in the background without keeping your terminal occupied. It’s particularly useful when you don’t need to monitor the logs in real time.


### Example:
```bash
docker compose up -d
```
- This command will create, start the services, and run them in the background.


### 4. **`docker compose down`**

This command stops and removes the containers, networks, and volumes defined in the `docker-compose.yml` file.

#### What it does:
- When you run `docker compose down`, Docker Compose will:
  1. Stop all the running containers created by `docker compose up`.
  2. Remove the containers.
  3. Remove any networks that were created as part of the `docker-compose.yml`.
  4. Optionally remove named volumes if you use the `-v` flag (e.g., `docker compose down -v`).
  
#### When to use:
- Use this when you want to completely stop and clean up the environment created by Docker Compose. This is useful when you're done working on a project or want to start fresh.

---


The image shows a simple chart explaining the meaning of exit status codes, commonly used in programming and shell scripting.

- **Status Code 0:**
-  process.exit(0)
  - The message says, *"We exited and everything is OK."* 
  - This means that when a program or script finishes and returns an exit code of `0`, it signifies successful execution without any errors.

- **Status Code 1, 2, 3, etc.:**
  - process.exit(1 or 2 or 3 .....)
  - The message says, *"We exited because something went wrong."*
  - Any non-zero exit code (1 or higher) indicates that an error or some issue occurred during the execution, and the program or script did not complete successfully.

In summary:
- Exit code `0` = success.
- Exit code `1` or greater = failure or error occurred.
- 

![image](https://github.com/user-attachments/assets/d89a1507-4dee-45d1-b855-125ec9385633)

```yml
version: '3'
services:
  redis-server:
    image: 'redis'
  node-app:
    restart: on-failure
    build: .
    ports:
      - '4001:5000'

```


### **`docker build -f Dockerfile.dev .`**

This command is used to build a Docker image from a **specific Dockerfile** (`Dockerfile.dev`) instead of the default `Dockerfile` in the current directory (`.`).

### Breakdown of the command:

- **`docker build`**: The command to build or create a Docker image.
- **`-f Dockerfile.dev`**: The `-f` flag allows you to specify a custom Dockerfile (in this case, `Dockerfile.dev`) instead of the default `Dockerfile`.
- **`.` (dot)**: Defines the build context  which in this case is the current directory, typically the directory where the app's code and Dockerfile are located.


### Why use a custom Dockerfile?

In development, you might have a different Dockerfile (e.g., `Dockerfile.dev`) for your development environment, with certain tools, debuggers, or configurations that are not needed in production. For production, you'd typically use the standard `Dockerfile` which would be optimized for performance and smaller in size.

---

### Example:

Suppose you have two Dockerfiles:



1. **`Dockerfile`**: For production
   ```Dockerfile
      # Use the official Node.js image as a base image
      # Use a minimal Node.js image
       FROM node:16-alpine
      
      # Set the working directory in the container
      WORKDIR /usr/src/app
      
      # Copy package.json and package-lock.json into the working directory
      COPY package*.json ./
      
      # Install dependencies
      RUN npm install --production
      
      # Copy the rest of the application code into the container
      COPY . .
      
      # Expose the port that the app runs on
      EXPOSE 3000
      
      # Command to run the application
      CMD ["npm", "start"]


   ```

2. **`Dockerfile.dev`**: For development
   
   ```Dockerfile
       # Use the official Node.js image as a base image
       # Use a larger Node.js image with more development tools
       FROM node:16
   
      # Set the working directory in the container
       WORKDIR /usr/src/app
      
      # Copy package.json and package-lock.json into the working directory
       COPY package*.json ./
      
       # Install additional development tools like nodemon for hot-reloading
       RUN npm install -g nodemon
      
      # Copy the rest of the application code into the container
       COPY . .
      
      # Expose the port that the app runs on
       EXPOSE 3000
     # Start the app with nodemon to enable live-reloading during development
       CMD ["nodemon", "app.js"]
   ```


### How to build using `Dockerfile.dev`:

To build the development image, you'd run:
```bash
docker build -f Dockerfile.dev -t my-app-dev .
```

- **`-f Dockerfile.dev`**: Instructs Docker to use the `Dockerfile.dev` instead of the default `Dockerfile`.
- **`-t my-app-dev`**: Tags the built image with the name `my-app-dev`.
- **`.`**: Specifies the current directory as the build context (where your application code and `Dockerfile` are located).

### What happens when you run this command:
1. Docker reads the instructions in `Dockerfile.dev`.
2. It uses the full Node.js image (`node:16`) instead of the smaller `node:16-alpine` version, which is better for development because it includes additional tools.
3. It installs **all** dependencies (not just the production ones) and includes extra development tools (like `nodemon` for hot-reloading).
4. Docker builds the image and tags it as `my-app-dev`.

### Example usage:
After building the development image, you can run it with:
```bash
docker run -p 3000:3000 my-app-dev
```

This command will run your development environment on port 3000, using the image built with the development Dockerfile.

---

### Summary:
- `docker build -f Dockerfile.dev .` builds a Docker image using the custom `Dockerfile.dev` instead of the default `Dockerfile`.
- This is commonly used to differentiate between development and production environments where different dependencies, tools, or configurations are needed.

##  Git-based development workflow with continuous integration (CI) and deployment to AWS

![image](https://github.com/user-attachments/assets/9445d083-3479-49c9-9b9a-5d2c22963646)


This image represents a simplified Git-based development workflow with continuous integration (CI) and deployment to AWS. Here's the breakdown:

1. **GitHub Repo**: This is the main source code repository hosted on GitHub. It manages different branches of the code.

2. **Feature Branches**: As a developer (represented by "You"), you create a new branch for each feature you are working on. This is done to isolate your changes from the main `master` branch. You push the changes to the GitHub repository under the `feature` branch.

3. **Pull Request**: After working on your feature, you submit a pull request (PR) to merge the `feature` branch into the `master` branch. This initiates a code review process where your changes are reviewed by others.

4. **Master Branch**: Once the pull request is approved and merged, your changes become part of the `master` branch, which typically represents the production-ready code.

5. **Travis CI**: After merging into the `master` branch, Travis CI (a continuous integration service) automatically runs tests and builds the code. If the tests pass and the build is successful, it continues to the next step.

6. **AWS Hosting**: Once the CI build is successful, the code is deployed to AWS (Amazon Web Services), where the application is hosted. This ensures that the latest changes are live and accessible to users.

In summary:
- You work on a feature branch.
- Create a pull request to merge changes into the `master`.
- Travis CI runs tests and builds the project.
- If successful, the code is deployed to AWS for production.

##  Git-based development workflow with continuous integration (CI) and deployment to AWS

![image](https://github.com/user-attachments/assets/83026666-e1c3-44ac-a37a-a41ac15e942b)

This process follows common DevOps practices with automated testing and deployment.


This diagram represents a typical DevOps workflow for deploying code changes across development (Dev), testing (Test), and production (Prod) environments. Here's an explanation of the flow:

1. **Dev Environment**:
   - **Create/change features**: Developers create or modify code features.
   - **Make changes on a non-master branch**: The changes are made in a separate branch, not directly on the master branch.
   - **Push to GitHub**: The changes are pushed to a remote Git repository like GitHub.
   - **Create Pull Request to merge with master**: A pull request (PR) is created, suggesting the changes be merged into the master branch after review.

2. **Test Environment**:
   - **Code pushed to Travis CI**: When the PR is created, the code is automatically pushed to a Continuous Integration (CI) tool like Travis CI for testing.
   - **Tests run**: Automated tests are executed to ensure the changes don't break existing functionality.
   - **Merge PR with master**: If the tests pass and the code review is successful, the pull request is merged into the master branch.

3. **Prod Environment**:
   - **Code pushed to Travis CI**: After merging with master, the code is again pushed to Travis CI for a final round of tests.
   - **Tests run**: Another round of automated tests is run to ensure stability before deploying to production.
   - **Deploy to AWS Elastic Beanstalk**: If the tests pass, the code is deployed to the production environment using AWS Elastic Beanstalk.

This workflow shows a standard CI/CD (Continuous Integration/Continuous Deployment) pipeline that emphasizes automated testing and deployment.


![image](https://github.com/user-attachments/assets/606407d4-811e-4733-b182-87187a97844d)

![image](https://github.com/user-attachments/assets/17f854c5-27f0-4a8f-bc8a-3dff4569f79f)


### **Build Phase** and Run Phase in Production grade Application


```
            Build Phase
           -------------
               |
        +-----------------+
        | Use node:alpine |
        +-----------------+
               |
 +------------------------------+
 | Copy the package.json file   |
 +------------------------------+
               |
     +-----------------------+
     | Install dependencies  |
     +-----------------------+
               |
      +----------------------+
      | Run 'npm run build'  |
      +----------------------+
               |
               v

            Run Phase
           ------------
               |
        +----------------+
        |   Use nginx    |
        +----------------+
               |
 +------------------------------------+
 | Copy over the result of 'npm run   |
 | build'                             |
 +------------------------------------+
               |
      +------------------+
      |   Start nginx    |
      +------------------+
```

This diagram represents a Docker multi-stage build process for deploying a Node.js application. It is divided into two phases:

### 1. Build Phase
   - **Use `node:alpine`**: A lightweight version of the Node.js image (Alpine Linux) is used to keep the build environment small.
   - **Copy the `package.json` file**: This step involves copying only the `package.json` file to the container. This is done first to leverage Docker’s caching layer, allowing faster builds if dependencies don’t change.
   - **Install dependencies**: With the `package.json` file copied, dependencies are installed.
   - **Run `npm run build`**: This command builds the production-ready version of the app, generating static files (usually placed in a `build` or `dist` folder).

### 2. Run Phase
   - **Use `nginx`**: The application will run on an Nginx server, so an Nginx Docker image is used in this phase.
   - **Copy over the result of `npm run build`**: The static files from the build phase are copied to the Nginx container.
   - **Start Nginx**: Nginx serves the static files, allowing the application to be accessible in production.

This setup is efficient because the final Docker image only includes the Nginx server and the static files, making it lightweight and optimized for deployment.

### Sample Example 

```dockerfile
# Build Phase
FROM node:alpine AS builder
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
RUN npm run build

# Run Phase
FROM nginx
COPY --from=builder /app/build /usr/share/nginx/html
```

### Explanation
- **Build Phase**:
  - Starts from a lightweight Node.js image (`node:alpine`).
  - Sets the working directory to `/app`.
  - Copies `package.json` for dependency installation.
  - Copies the rest of the application files and builds the project.

- **Run Phase**:
  - Uses the `nginx` image to serve the static files.
  - Copies the built files from the build phase into the Nginx HTML directory (`/usr/share/nginx/html`).



